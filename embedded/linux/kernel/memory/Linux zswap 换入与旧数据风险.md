# zswap 换入时，为什么写了 99 却可能读到 42？

> Kernel Labs 第 06 课 · ARM64 · Armbian linux-rockchip 6.1.172

一页内存被换出后，最新内容可能只保存在内存里的压缩副本中。把它取出来，有时还得先申请一小块临时空间。如果申请失败，上层又去读了没有更新的交换槽，程序就可能得到一个过期的值。危险在于读操作本身看起来成功了。

[Armbian 补丁 b6f26b86](https://github.com/armbian/linux-rockchip/commit/b6f26b86d07a6aae71f808b0b8472def1d3249c9) 回移了 [Linux 上游 8d9b6370](https://github.com/torvalds/linux/commit/8d9b63708ddd1ac51e0260c7b8f641daf01f4caf)。上游说明这两次分配可以睡眠。Armbian 在回移说明里补充了 6.1 上的静默数据损坏风险。下面沿这版源码核对它成立的条件。**99 和 42 是演示用的字节，实际故障未经复现。**

## 先做一次对照

在本地项目 `~/iotahydrae/kernel-labs` 执行 `npm run dev`，打开 [zswap 换入实验](http://127.0.0.1:5189/#zswap)。点「自动播放」，或点编号逐步走。停在第 8 步「重试」切换场景，接着退回第 4 步「申请」对照源码。

| 场景 | 临时区 | `frontswap_load` | 在示例条件下读到 |
| --- | --- | --- | --- |
| 改前 · 分配失败 | `GFP_ATOMIC` 返回空指针 | `-ENOMEM` | 后端旧值 42 |
| 改后 · 回收成功 | `GFP_KERNEL` 回收后分配成功 | `0` | zswap 最新值 99 |
| 改后 · 仍然失败 | `GFP_KERNEL` 也返回空指针 | `-ENOMEM` | 后端旧值 42 |

这三个场景固定了分配结果，用来比较控制流。改前也可以分配成功。读到 42 还需要后端恰好残留 42、期间没有更新、读取和后续映射都成功。

## 1. 从 C 语言的一次读取开始

在「入口代码」中打开 `zswap.c`，或把下面的程序保存为同名文件。`p` 指向 `mmap` 得到的私有匿名页。先看 `*p = 99`，再看 `unsigned char x = *p`。

```c
// Linux. Observe a byte across a pause. This does not force swap or inject failures.
#include <stdio.h>
#include <sys/mman.h>
#include <unistd.h>

int main(void)
{
    size_t size = getpagesize();
    volatile unsigned char *p = mmap(NULL, size, PROT_READ | PROT_WRITE,
        MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) {
        perror("mmap");
        return 1;
    }

    *p = 99;
    sleep(1);
    unsigned char x = *p;
    printf("x = %u\n", (unsigned)x);

    return munmap((void *)p, size) != 0 || x != 99;
}
```

在 Linux 上进入示例所在目录，编译并运行。

```sh
cc -O0 -g -Wall -Wextra zswap.c -o zswap
./zswap
```

正常预期为 `x = 99`。程序只申请一页，`sleep(1)` 只暂停一秒。它不强制换出，也不制造内存分配失败。即使没有 swap，程序仍可正常打印 99。

在本例的 ARM64 反汇编中，写入对应 `strb w1, [x0]`，读取对应 `ldrb w0, [x0]`。有交叉工具链时可以在其他架构的 Linux 上查看指令。

```sh
aarch64-linux-gnu-gcc -O0 -g -c zswap.c -o zswap.o
aarch64-linux-gnu-objdump -dS --disassemble=main zswap.o
```

寄存器编号可能随编译器和选项变化。关键是读取 `*p` 这条普通指令。若页已换出，CPU 访问虚拟地址时无法完成地址翻译，触发同步数据异常。程序无需主动调用 `read()`。建映射、暂停、打印各有自己的系统调用，这里只追踪那次内存读取。

## 2. 先看更早发生的换出

内核要腾出物理内存时，可能选中这个匿名页。swap 是交换空间，槽号指明该页在后端的位置。zswap 让内核先尝试把页压缩后保存在 RAM 中，省下一次后端写入。

```text
写入 99 完成
    ↓ 稍后内核决定回收该页
swap_writepage
    → frontswap_store → __frontswap_store
        → zswap_frontswap_store → 压缩并按槽号登记
    ← 返回 0
    → goto out，跳过 __swap_writepage
```

关键证据在 [mm/page_io.c 第 200–206 行](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/page_io.c#L200-L206)。

```c
if (frontswap_store(&folio->page) == 0) {
    folio_start_writeback(folio);
    folio_unlock(folio);
    folio_end_writeback(folio);
    goto out;
}
ret = __swap_writepage(&folio->page, wbc);
```

若原物理页随后被回收，普通 swap cache 里也不再有未压缩的页，那么 **zswap 里的 99 可能是唯一的最新副本**。假设这个槽早先残留 42，后端就仍是 42。程序本身从未向 `*p` 写过 42。

## 3. 再看换入的完整上下文

点 [读取语句对应的 ARM64 入口](http://127.0.0.1:5189/#zswap/zold/zSync)，从异常一路跟到临时缓冲区。以下选取普通匿名页、swap cache 未命中、普通块设备、按 VMA 预读的一条路径。图里还包含间接调用和返回后的判断。

```text
EL0  unsigned char x = *p;     ldrb 触发 Data Abort
 ↓
EL1  el0t_64_sync_handler → el0_da → do_mem_abort
     → do_translation_fault → do_page_fault → __do_page_fault
     → handle_mm_fault → __handle_mm_fault → handle_pte_fault
     → do_swap_page
         → swapin_readahead → swap_vma_readahead
         → swap_readpage
             → frontswap_load → __frontswap_load
             → frontswap_ops->load → zswap_frontswap_load
             ← 0 或 -ENOMEM
         ← 直接用解压页，或读后端并等待 I/O 完成
     → 检查页已就绪 → set_pte_at 恢复映射
 ↓
EL0  异常返回，重试 ldrb，x 才取得值
```

- [ARM64 异常分发](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/arch/arm64/kernel/entry-common.c#L649-L659) 根据异常原因走 `el0_da` 分支。接下来在 [fault.c](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/arch/arm64/mm/fault.c#L660-L670) 处理用户地址翻译失败。
- [handle_pte_fault](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/memory.c#L5025-L5034) 区分空页表项和已换出的条目。本例的页表项保留了查找 swap 的信息。
- [do_swap_page](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/memory.c#L3835-L3889) 先查普通 swap cache。这里选择 [预读分支](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/swap_state.c#L811-L826)，满足同步设备等条件时也能直接进入 `swap_readpage`。
- [__frontswap_load](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/frontswap.c#L202-L222) 通过操作表执行 [zswap 绑定的 load 回调](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zswap.c#L1442-L1447)。查到压缩对象之后，才需要讨论如何把它取出来。

## 4. 两行修改，为什么都能睡眠？

[父提交 a21efefc 的换入代码](https://github.com/armbian/linux-rockchip/blob/a21efefcf2b5731d1df0505ddf725af6e5530cfb/mm/zswap.c#L1338-L1348) 和 [补丁后的代码](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zswap.c#L1338-L1348) 只差分配标志。另一个修改点在 [zswap_writeback_entry](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zswap.c#L956-L968)。

```diff
- tmp = kmalloc(entry->length, GFP_ATOMIC);
+ tmp = kmalloc(entry->length, GFP_KERNEL);

- tmp = kmalloc(PAGE_SIZE, GFP_ATOMIC);
+ tmp = kmalloc(PAGE_SIZE, GFP_KERNEL);
```

第一处按压缩长度申请，服务于当前页面的换入。第二处按整页大小申请，服务于将压缩对象写回后端的另一条路径。写回的这次申请失败会提前返回，下面的旧值风险发生在换入路径。

| 分配标志 | 允许当前任务睡眠、直接回收 | 内存紧张时的取舍 |
| --- | --- | --- |
| `GFP_ATOMIC` | 不允许 | 有机会动用部分应急储备，无法等待直接回收，仍会失败 |
| `GFP_KERNEL` | 允许 | 可以回收后重试，可能增加等待时间，也会失败 |

这里的直接回收指当前申请内存的任务自己参与腾出空间。提交标题中的 atomic pool 可以理解为对应急内存储备的使用。普通 `kmalloc(GFP_ATOMIC)` 没有一块保证分配成功的独立专用池。参见 [GFP 标志说明](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/include/linux/gfp_types.h#L274-L280)。

最容易看反的条件是 `!zpool_can_sleep_mapped(...)`。它询问的是 **压缩对象保持映射的那一段时间** 能否睡眠。对照 [zpool 新增的注释](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zpool.c#L386-L402)、[zsmalloc 的映射约束](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zsmalloc.c#L1214-L1229) 和 [实际执行顺序](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zswap.c#L1320-L1365)。

| 行号 | 动作 | 本例的睡眠限制 |
| --- | --- | --- |
| 1321–1328 | 持有树的自旋锁，查找条目并取得引用 | 持锁时不能睡眠，随后解锁 |
| 1338–1344 | `kmalloc(entry->length, GFP_KERNEL)` | 已解锁，尚未映射，可以睡眠 |
| 1348–1355 | `map → memcpy → unmap` | 使用 zsmalloc，保持映射时不能睡眠 |
| 1359–1365 | `mutex_lock → crypto_wait_req → mutex_unlock` | 已解除映射，可以等待解压 |

临时区起到隔离作用。先把压缩数据搬到独立缓冲区，解除映射之后才执行可能等待的操作。补丁没有在禁止睡眠的区间里新增等待。

## 5. 找到了条目，为何还会去读后端？

沿着返回值往上看，三个函数分别知道不同的事。

1. [zswap_frontswap_load](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zswap.c#L1320-L1344) 查不到条目返回 `-1`。找到条目但 `kmalloc` 返回 `NULL` 时设 `ret = -ENOMEM`，放下引用，跳过解压。
2. [__frontswap_load](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/frontswap.c#L214-L222) 原样返回 `ret`，这时仍能区分两种失败。
3. [swap_readpage](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/page_io.c#L473-L497) 只判断 `frontswap_load(page) == 0`。两种非零结果都继续走后端读取。

```c
if (frontswap_load(page) == 0) {
    SetPageUptodate(page);
    unlock_page(page);
    goto out;
}
```

如果后端没有最新副本，情况就危险了。[块设备完成回调](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/page_io.c#L55-L72) 在 I/O 成功时执行 `SetPageUptodate`。它能确认读取完成，无法知道 zswap 的副本更新。内核通过 [页状态检查](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/memory.c#L3964-L3972)，[重新安装页表项](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/memory.c#L4070-L4082)，程序再读就可能取得 42，整个过程没有向程序报告这次数据错误。

若后端读失败，通常会走页错误路径。若后端恰好包含相同内容，程序也观察不到差异。这些情况和示例中的静默旧读需要分别判断。

## 6. 如何评估补丁的作用范围

**补丁给分配器更多机会，保留了原来的错误处理。** `GFP_KERNEL` 降低了这条路径在内存紧张时失败的风险。它没有保证每次都申请成功，也没有让 `swap_readpage` 区分未命中与恢复失败。

- 只有 zswap 实际处理该页才涉及上述路径。zram 是压缩块设备，常见为 `/dev/zram0`。启用 zram 或 zsmalloc 本身不能证明使用了 zswap。
- 在这个版本里，[zsmalloc](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zsmalloc.c#L426-L437) 没有设置 `sleep_mapped`，普通压缩页会用到临时区。它也没有提供 zpool 的 `shrink` 回调，不能把这里的换入和 zpool 驱逐写回串成一次必经调用。
- [zbud](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/zbud.c#L603-L611) 和 [z3fold](https://github.com/armbian/linux-rockchip/blob/b6f26b86d07a6aae71f808b0b8472def1d3249c9/mm/z3fold.c#L1673-L1681) 设置了 `sleep_mapped = true`，跳过这两处临时分配。`entry->length == 0` 的等值页也有独立的填充分支。

可以在目标 Linux 上只读检查以下信息。

```sh
uname -r
cat /proc/swaps
if [ -r /proc/config.gz ]; then
    zgrep -E 'CONFIG_(SWAP|ZSWAP|ZRAM|ZSMALLOC)(=| )' /proc/config.gz
elif [ -r "/boot/config-$(uname -r)" ]; then
    grep -E 'CONFIG_(SWAP|ZSWAP|ZRAM|ZSMALLOC)(=| )' "/boot/config-$(uname -r)"
fi
for param in enabled zpool; do
    file="/sys/module/zswap/parameters/$param"
    if [ -r "$file" ]; then
        printf '%s = ' "$param"
        cat "$file"
    fi
done
```

先核对实际内核版本和编译配置，再看当前 swap 设备、zswap 开关及分配器。配置文件不可读时，不能据此断言功能关闭。开关和统计量也无法证明某一次读取走过哪条路径。

## 回看源码时，试着回答三个问题

1. 哪一行让后端没有拿到 99？[回到换出时的 goto out](http://127.0.0.1:5189/#zswap/zstore/zSkip)。
2. 为什么可以用 `GFP_KERNEL`？[在申请点向前找解锁，向后找映射](http://127.0.0.1:5189/#zswap/zrestore/zKernel)。
3. 哪一层开始把 `-ENOMEM` 和 `-1` 一样处理？[查看改后仍失败的分支](http://127.0.0.1:5189/#zswap/zfail/zFallback)。

读这种补丁可以沿两个方向查。向下看分配和映射期间的约束，向上看调用者如何解释每个返回值。两边连起来，才能解释一行内存分配代码为什么可能影响用户程序读到的数据。

## 7. RK3588 工程核对记录

2026-12-28 核对本地源码和构建产物。两份配置都关闭了 `CONFIG_ZSWAP`，按这些配置构建的内核不会进入本课的 zswap 路径。仅针对这一处问题，无需紧急给这两份构建单独回移补丁。若启用 zswap，应重新检查实际源码和分配器。

| 检查项 | Rockchip 6.1.172 | Armbian 6.12.81-5 |
| --- | --- | --- |
| `CONFIG_SWAP` | y | y |
| `CONFIG_ZSWAP` | 关闭 | 关闭 |
| `CONFIG_ZRAM` | m | y |
| `CONFIG_ZSMALLOC` | m | y |
| 解压临时区 | 保留旧的 `GFP_ATOMIC` 写法 | 需要复制时复用每 CPU 的预分配缓冲区 |

- 6.1 工程位于 `~/liberai/ubuntu-lsp-rk3588`，配置见 `build/rootfs/boot/config-6.1.172` 第 870–872、2203 行。`kernel-6.1/mm/zswap.c` 第 961、1339 行仍是旧的分配方式。源码里存在这个函数，不代表当前内核编进了它。
- 6.12 工程位于 `~/liberai/linux-rockchip`，配置见 `out/rk3588-lsp-evb-6.12.81-5/compiled.config` 第 912–914、1877 行。对照 [准备每 CPU 缓冲区](https://github.com/armbian/linux-rockchip/blob/45cea72b744f9143fc6195e1195eadc7c5b40fa7/mm/zswap.c#L814-L827) 和 [解压时复用缓冲区](https://github.com/armbian/linux-rockchip/blob/45cea72b744f9143fc6195e1195eadc7c5b40fa7/mm/zswap.c#L1009-L1036)。这条路径把临时区申请提前到 CPU 压缩上下文初始化阶段。
- 本机编译运行示例读回 `x = 99`，另用 ARM64 交叉编译核对了 `strb` 和 `ldrb`。本次没有连接开发板、验证实际运行内核或复现静默数据损坏。

继续阅读 [[Linux 缺页与写时复制]]、[[Linux 内存回收与 OOM]]、[[Kernel API - kmalloc]]、[[Kernel API - spin_lock_irqsave]] 和 [[Kernel API - mutex]]。
