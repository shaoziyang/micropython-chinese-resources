# 在 E906 上运行 micropyhton
-- 在 T527 Allwinner 芯片的 E906 上运行 MicroPython

![](radxa-cubie-a5e.webp)

Radxa Cubie A5E 是一块内有惊喜的小板子。它的 Allwinner T527 在八个 ARM Cortex-A55 核心上运行 Linux，而在它们旁边，是一个 200 MHz 的玄铁 E906 RISC-V 核心，Linux 从不使用它。我们把 MicroPython 放到那个 RISC-V 核心上，并从 Linux 上的 Python 驱动它。E906 通过 I²C 读取指南针或通过 UART 读取 GPS，数据通过两个处理器之间的链路返回。无需重新构建固件，无需重新烧录，实验之间无需重启。在它运行期间，AbstractX Studio —— 我们运行在 PC 上的原生桌面工程工作台 —— 提供对协处理器的实时可见性：CPU 利用率、每次中断的微秒级开销、逐行源码分析，以及交互式提示符，所有这些都不会阻塞硬实时执行。

> 板载实况：AbstractX Studio 显示 E906 的实时心跳。每秒一次，它使用亚微秒级非侵入式二进制遥测更新 CPU 负载、每任务执行百分比以及每次中断的精确微秒开销。

**简而言之**

- **一颗芯片，两个世界。** 八个 Cortex-A55 核心运行 Linux：网络、文件、完整的 Python。一个小型 RISC-V 核心 E906 则空闲出来做实时工作：传感器、计时、控制回路。
- **设备树决定谁拥有哪些引脚。** `/boot/config.txt` 中的一行设置让 U-Boot 将 GPS UART、指南针 I²C 总线和一些 DMA 通道交给 E906，而不是 Linux。
- **Linux 通过加载固件文件来启动 E906**，两者通过共享内存传递消息进行通信，并用一个硬件门铃说“现在看”。该消息系统称为 RPMsg。
- **AbstractX 是 E906 上的固件**：一个带有中断驱动驱动的小型事件循环。MicroPython 在其中运行，因此 E906 可以运行你发送给它的 Python。
- **Linux 上的 Python 与 E906 上的 Python 对话。** 一个 20 行的 Linux 脚本可以在 E906 上运行代码或读取其 CPU 负载。AbstractX Studio 是一个运行在 PC 上的专用桌面工程工作台，提供交互式 REPL 和实时硅片可观测性仪器（裸机 top、perf 和软件逻辑分析仪时间线）。
- **重点在于学习速度**：用 Python 试验硬件，测量其开销，然后在同一套驱动上用 C++ 编写快速版本。

• • • • •

完整说明：https://www.hackster.io/MichalsTC/running-micropython-on-e906-c8ca9d
