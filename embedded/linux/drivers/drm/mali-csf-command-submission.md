# Mali-G610 的 CSF 工作原理：GPU 怎样执行一次绘制

> 以 RK3588 的 Mali-G610 为例，Mesa 把绘制请求编成 GPU 命令，Linux Panthor 管理任务依赖和提交队列，GPU 内的 CSF 前端借助固件调度队列，由执行单元计算并写出像素。

## TL;DR

- Mesa 通过 `DRM_IOCTL_PANTHOR_GROUP_SUBMIT` 提交命令流的 GPU 地址、长度和同步要求。Linux 6.18 的 Panthor 自己维护 GPU 读取的环形队列。
- Doorbell 是通知 GPU 有工作可查的寄存器。真正的命令留在内存里，GPU 通过自己的页表读取。
- 一次绘制中，GPU 先处理几何并分块，再按块执行片元着色。提交成功、渲染完成和扫描上屏是三个不同的时点。

内核路径以 Linux 6.18.62 为准，用户态以 Mesa 26.0.0 的 Panfrost OpenGL 驱动为例。

## 一次绘制怎样走到 GPU

```mermaid
sequenceDiagram
    participant M as Mesa
    participant P as Linux Panthor
    participant F as GPU 的 CSF 前端
    participant E as Tiler 和着色器核心
    M->>M: 生成命令流和着色器程序
    M->>P: GROUP_SUBMIT 提交 GPU 地址、长度和依赖
    P->>P: 等依赖就绪，写入环形队列
    P->>F: 通知队列有新任务
    F->>E: 调度绘制工作
    Note over F,E: GPU 把像素写到渲染目标
    F-->>P: JOB 中断报告同步更新
    P-->>M: 完成 fence 可供等待
```

### Mesa 生成什么

以一个带纹理的三角形为例，应用发出 `glDrawElements()`，Mesa 准备顶点、索引、纹理、渲染目标和 shader 的机器代码，并生成控制 GPU 的命令流。**命令流描述何时执行、用哪些状态和地址。Shader 程序描述每个顶点或片元要计算什么。** 一次提交可以包含多个 draw。

这些资源在 GPU 虚拟地址空间里以缓冲对象（BO）组织。对应的 `VM_BIND` 把 BO 映射到 GPU 虚拟地址，GPU MMU 依据页表访问底层内存。提交里的 `stream_addr` 是 GPU 地址，`stream_size` 是命令流字节数，`queue_index` 指定调度组里的目标队列。

### Panthor 怎样派工

| 对象 | 作用 |
| --- | --- |
| 调度组（group） | 由 `GROUP_CREATE` 创建，关联一个 GPU VM，包含一条或多条队列 |
| 队列（queue） | 有一块 Panthor 管理的 ring buffer。一条队列可以提交几何、片元等多种工作 |
| CSG slot | 固件接口中可容纳一个活动调度组的槽位。槽位数量由固件接口报告，待运行组多于槽位时，内核按优先级和时间片轮换调度组 |

`panthor_ioctl_group_submit()` 创建 job、登记等待和完成同步，再把 job 交给 DRM GPU scheduler。依赖满足后，`queue_run_job()` 在 ring 中写入缓存维护、`CALL` 和完成同步等指令。这里的 `CALL` 跳到 Mesa 事先写好的间接命令流。

Panthor 先写 ring，再用写屏障保证这些指令先于新 `INSERT` 位置发布。前端用 `EXTRACT` 反馈环形队列的消费位置。组已占用 CSG slot 时，Panthor 写 `CSF_DOORBELL()` 通知设备；组尚未占用槽位时，该组进入内核的调度路径。GPU 内的微控制器（MCU）运行 CSF 固件，借助共享的请求、应答和状态页面与驱动协调执行。

### 硬件怎样画出三角形

1. **顶点与分块。** `RUN_IDVS` 启动索引绘制的顶点处理和分块工作。硬件执行顶点着色，得到用于光栅化的位置。Tiler 按三角形覆盖的屏幕小块组织图元，同一三角形可以涉及多个小块。
2. **光栅化与片元着色。** Mesa 写入的命令先等待分块完成，再发 `RUN_FRAGMENT`。GPU 按块处理覆盖的片元，着色器核心对纹理采样并计算颜色，图形管线处理深度、混合等状态，将结果写入渲染目标。

这是 Mali 的基于分块的渲染（tile-based rendering）。在处理同一个小块时，颜色和深度等中间数据可以留在片上，减少反复访问系统内存。用 FBO 做离屏渲染时也走类似路径，完成后可以由 CPU 读回，或作为后续 GPU 操作的输入。上屏则要把可扫描的缓冲区交给显示控制器。显示端见 [[Linux DRM KMS 显示管线]]。

## 怎样判断工作完成

1. `GROUP_SUBMIT` 返回 0，说明内核已接受提交。任务此时可能仍在等待依赖或 CSG 槽位。
2. 正常执行时，内核写入的命令尾部先等待本 job 的工作，再用 `SYNC_ADD64` 递增共享完成序号。GPU 的 JOB 中断到达后，Panthor 处理固件同步事件。工作队列中的 `group_sync_upd_work()` 将该序号与在途 job 的序号比较，触发对应的 `dma_fence`。异常退出也可能触发带错误的 fence。
3. 用户态可以通过 DRM syncobj 等机制等待渲染完成。可显示的缓冲区交给 KMS 后，何时上屏、旧缓冲何时可复用，由显示提交及其完成事件决定。

若 GPU 连渲染节点都没注册，先查固件和 probe。需要在板上判定是否确实执行了 shader，可按 [[rk3588-panthor-firmware-and-black-screen#GPU 已正常渲染，桌面仍黑屏|Panthor 黑屏排查中的离屏读回步骤]] 核对硬件 renderer 和输出像素。

## 参考

- Linux 6.18.62 的用户态接口与 ioctl 入口。[panthor_drm.h](https://github.com/gregkh/linux/blob/v6.18.62/include/uapi/drm/panthor_drm.h) · [panthor_drv.c](https://github.com/gregkh/linux/blob/v6.18.62/drivers/gpu/drm/panthor/panthor_drv.c)
- Linux 6.18.62 的调度、ring 编排、固件共享接口和事件处理。[panthor_sched.c](https://github.com/gregkh/linux/blob/v6.18.62/drivers/gpu/drm/panthor/panthor_sched.c) · [panthor_fw.h](https://github.com/gregkh/linux/blob/v6.18.62/drivers/gpu/drm/panthor/panthor_fw.h) · [panthor_fw.c](https://github.com/gregkh/linux/blob/v6.18.62/drivers/gpu/drm/panthor/panthor_fw.c)
- Mesa 26.0.0 的 CSF 绘制和提交见 `csf_emit_fragment_job()`、`csf_prepare_qsubmit()`、`csf_submit_gsubmit()`，GPU 映射见 Panthor 内核后端。[pan_csf.c](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.0.0/src/gallium/drivers/panfrost/pan_csf.c) · [panthor_kmod.c](https://github.com/chaotic-cx/mesa-mirror/blob/mesa-26.0.0/src/panfrost/lib/kmod/panthor_kmod.c)
- 分块内存与渲染目标读写的关系。[Khronos Vulkan Samples 的 Render Passes 示例](https://github.com/KhronosGroup/Vulkan-Samples/blob/main/samples/performance/render_passes/README.adoc)
- Charliechen，2026-12-08。[RK3588 移植：初步尝试 GPU 驱动](https://mp.weixin.qq.com/s/ssCnH54brOlxude4-MjG0g)
