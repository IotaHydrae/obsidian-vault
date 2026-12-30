# RK3588 Mali-G610：Panthor 固件缺失与桌面黑屏排查

> RK3588 有开机画面、进桌面却黑屏时，先确认 Panthor 是否注册了自己的渲染节点。若内核报告 CSF 固件加载失败，分别核对请求时机、完整路径和固件格式。

## TL;DR

- 启动画面主要验证显示输出。沿 `Panthor probe → renderD* → Mesa 硬件渲染 → KMS 扫出` 找首次失败的位置。
- Linux 6.18 LTS 上，Mali-G610 请求 `arm/mali/arch10.8/mali_csffw.bin`。内建驱动早期请求时，固件须已在 initramfs 或内核镜像里。仅有 `.zst` 文件时，还要确认加载器支持该格式。
- DRM 节点编号会变。用 sysfs 查驱动归属，再用 EGL renderer 和离屏像素读回验证硬件渲染。

## 定位黑屏发生在哪一层

在目标板上检查同一次启动的日志和节点。GNOME 黑屏时可从串口或 SSH 执行。

~~~sh
journalctl -b -k --no-pager | grep -Ei 'panthor|fb000000\.gpu|mali_csffw'
find /sys/class/drm -maxdepth 1 -name 'renderD*' -exec ls -ld '{}/device/driver' \;
journalctl -b _COMM=gnome-shell --no-pager
~~~

| 观察 | 下一步 |
| --- | --- |
| 找不到 Panthor 的节点，也没有固件请求 | 核对生效 DTB、`CONFIG_DRM_PANTHOR`、GPU 设备是否创建，以及供电、时钟、电源域和延迟探测错误 |
| `Direct firmware load for arm/mali/arch10.8/mali_csffw.bin failed with error -2`，随后有 `Failed to load firmware image 'mali_csffw.bin'` | `-2` 是 `-ENOENT`。检查请求时可见的目录、符号链接目标、压缩格式与内核配置 |
| 有 `Invalid firmware magic` 或 MCU 启动失败 | 加载器可能已交出字节。核对固件内容、版本、解压结果及固件启动日志 |
| 有 `Initialized panthor ...` 且 render 节点的驱动链接指向 `panthor` | 验证当前应用是否真在用这块 GPU，然后查合成器与 KMS 的缓冲交换 |

`gbm_surface_lock_front_buffer failed` 或 EGL `0x3003`（`EGL_BAD_ALLOC`）只定位到用户态故障现象。即使 `renderD128` 存在，也可能属于别的设备；`cardN` 是 DRM 主节点，具备 KMS 能力的设备才提供模式设置和扫出。

## 设备树到 DRM 注册

Linux 6.18.62 的 RK3588 SoC DTSI 已定义 `gpu@fb000000`、`"rockchip,rk3588-mali", "arm,mali-valhall-csf"`、时钟、中断和 GPU 电源域，默认禁用 GPU。下面是主线 ROCK 5B 板级片段。移植时按目标板原理图确定 regulator，`mali-supply` 是 GPU 设备的供电引用，`domain-supply` 是电源域的供电引用。

~~~dts
&gpu {
	mali-supply = <&vdd_gpu_s0>;
	status = "okay";
};

&pd_gpu {
	domain-supply = <&vdd_gpu_s0>;
};
~~~

`panthor_probe()` 进入 `panthor_device_init()`，先准备供电、时钟和 GPU 资源、读取硬件属性并初始化 MMU，再由 `panthor_fw_init()` 读取 CSF 固件、启动 MCU、初始化共享接口。随后初始化调度器，最后调用 `drm_dev_register()`。因此日志出现 `Mali-G610 id` 只能确认已读到硬件标识。看到 `CSF FW using interface ...` 可确认驱动已读取固件接口，最终还要看 DRM 注册和节点归属。固件就绪后的绘制流程见 [[mali-csf-command-submission|Mali-G610 CSF 与 GPU 命令提交]]。

## 固件怎样赶上 probe

三种交付方式见 [[Kernel API - request_firmware#启动阶段如何提供固件]]。使用 initramfs 时，需要把请求名和它引用的文件都打进归档。采用无 initramfs 的内建方案时，配置 `CONFIG_FW_LOADER=y`、`CONFIG_DRM_PANTHOR=y`，并指定如下固件名和构建目录。

~~~kconfig
CONFIG_EXTRA_FIRMWARE="arm/mali/arch10.8/mali_csffw.bin"
CONFIG_EXTRA_FIRMWARE_DIR="/path/to/staged-firmware"
~~~

如果目标发行版只提供压缩文件，在构建机上把**请求路径对应的文件**解压到上述构建目录。用标准输入读取，可跟随发行版包里的符号链接。

~~~sh
fw=arm/mali/arch10.8/mali_csffw.bin
firmware_root=/path/to/target-rootfs/usr/lib/firmware
fwdir=/path/to/staged-firmware
mkdir -p "$fwdir/${fw%/*}"
zstd -t < "$firmware_root/$fw.zst" &&
    zstd -dc < "$firmware_root/$fw.zst" > "$fwdir/$fw" &&
    sha256sum "$fwdir/$fw"
~~~

某些发行版版本把 `arch10.8` 的文件做成指向 `arch10.10` 的链接。上游 `linux-firmware` 的 `WHENCE` 分别列出了这两个条目，按目标包的实际文件和链接取用。记录固件来源版本和 SHA-256，再构建镜像。启动后以实际运行镜像的固件接口日志和 Panthor 节点为准。单独在 `Image` 上找到文件名，只能确认存在对应字符串。

## GPU 已正常渲染，桌面仍黑屏

1. 在目标会话中用 `eglinfo -B` 查对应平台的 renderer。Mali-G610 的 Mesa renderer 字符串可能包含 `Panfrost`，内核驱动归属仍查 sysfs。若目标上下文显示 `llvmpipe`，检查 Mesa 安装、节点权限及设备选择。
2. 要把渲染与物理屏分开验收，选定 Panthor 对应的 EGL 设备，建立离屏上下文，用 shader 渲染到 FBO，再用 `glReadPixels()` 比对已知像素。记录 renderer 与读回结果，可排除软件回退或只有上下文创建成功的情况。
3. 渲染通过后，查 dma-buf 能否从 GPU 导入 Rockchip KMS，以及目标 plane 的 `IN_FORMATS` 是否支持实际的 FourCC 与 modifier 组合。共享缓冲无需 CPU 搬运的前提是两端能导入同一布局并满足同步要求。
4. 提交新缓冲要等渲染完成，回收旧缓冲要等显示端切走，并确认其余使用者也已释放。新帧的渲染 fence 不能证明扫描端已释放旧帧。Atomic 检查与提交方法见 [[Linux DRM KMS 显示管线]]。

## 案例与依据

Charliechen 的案例使用 RK3588 迅为板、Ubuntu 26.04、内建 Panthor 和无 initramfs 的启动链。故障时有 `gbm_surface_lock_front_buffer failed`，仅见显示用 `card0`，Panthor 报固件加载失败。内建解压后的固件并重启，作者观察到 `CSF FW using interface v1.5.0`、`Initialized panthor 1.8.0` 和 1024 × 600 屏上的 GNOME 桌面，后续也报告离屏 GLES 3.1 读回通过。节点编号和日志版本仅用于对照这次实测。本文的调用路径与板级示例以 Linux 6.18.62 源码为据，真机结果来自作者。

- Charliechen，2026-12-08。[RK3588 移植：初步尝试 GPU 驱动](https://mp.weixin.qq.com/s/ssCnH54brOlxude4-MjG0g)
- Linux 6.18.62 的 probe 顺序、GPU ID 读取与固件路径拼接。[panthor_device.c](https://github.com/gregkh/linux/blob/v6.18.62/drivers/gpu/drm/panthor/panthor_device.c) · [panthor_hw.c](https://github.com/gregkh/linux/blob/v6.18.62/drivers/gpu/drm/panthor/panthor_hw.c) · [panthor_fw.c](https://github.com/gregkh/linux/blob/v6.18.62/drivers/gpu/drm/panthor/panthor_fw.c)
- Linux 6.18.62 的 GPU binding、SoC 资源与板级供电。[arm,mali-valhall-csf.yaml](https://github.com/gregkh/linux/blob/v6.18.62/Documentation/devicetree/bindings/gpu/arm%2Cmali-valhall-csf.yaml) · [rk3588-base.dtsi](https://github.com/gregkh/linux/blob/v6.18.62/arch/arm64/boot/dts/rockchip/rk3588-base.dtsi) · [ROCK 5B 系列公共 DTSI](https://github.com/gregkh/linux/blob/v6.18.62/arch/arm64/boot/dts/rockchip/rk3588-rock-5b-5bp-5t.dtsi)
- 固件目录与 Mesa 驱动支持。[linux-firmware WHENCE](https://gitlab.com/kernel-firmware/linux-firmware/-/blob/main/WHENCE) · [Mesa Panfrost 文档](https://docs.mesa3d.org/drivers/panfrost.html)
- DRM 节点的访问范围与 plane 格式声明。[Render nodes](https://github.com/gregkh/linux/blob/v6.18.62/Documentation/gpu/drm-uapi.rst#render-nodes) · [drm_plane.c](https://github.com/gregkh/linux/blob/v6.18.62/drivers/gpu/drm/drm_plane.c)
