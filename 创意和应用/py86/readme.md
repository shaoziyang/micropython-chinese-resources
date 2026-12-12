# PY86 - 面向 16 位 DOS 的 Python 3

Py86 是一个独立的、面向 DOS 的 MicroPython 移植版。它将 Python 3 语言及内置模块的实用子集带到了实模式 16 位 MS-DOS 环境，包括 8086、8088 以及诸如 Tandy 1000 EX 的 NEC V20 系统。

本仓库作为独立的 Py86 项目维护，并非 MicroPython 的上游贡献。它既不是官方的 MicroPython 发行版，也不是完整的桌面版 CPython。解释器基于固定版本的 MicroPython 1.29.0，并包含针对 DOS 的适配及 Open Watcom 16 位代码生成。

![](py86.webp)

## 当前实现

- **CPU 与环境**： 8086/8088/NEC V20，16 位实模式 DOS，Open Watcom C16 大内存模型。主要物理测试机是配备 XT-IDE/CF 的 7 MHz NEC V20 Tandy 1000 EX。
- **Python 引擎**： 固定于 MicroPython 1.29.0，具有 1 KiB 解析器内存区和针对性的编译器优化；DOS 原生终端、文件、时间和文本模式 curses 支持；交互式 Tab 补全；捆绑 math、random、os、time、datetime、json、re、hashlib 和 gc 功能（可用性和覆盖范围各异）。
- **默认垃圾回收器**： 经过测试的数据感知保守 GC 使用有界 512 字节侧位图跳过扫描已知无指针的原始字符串和 bytearrays。它保留了 2 位分配表、重叠的 16 位远指针根扫描和安全回退。这不是增量 GC。
- **上游回溯移植**： 使用连续的非转义字节运行优化 JSON 字符串序列化；修正了格式错误的 eval() 输入以及从整数/字符串子类构造 bytearray() / bytes() 的问题。几何字符串缓冲区增长在生产运行时中仍被禁用。
- **打包**： master 分支在发布版本化发行版之前运行 DOSBox 集成检查、虚拟机损坏检查、24/32/48 KB GC 突变/重分配压力测试以及 24/48/60 KB 下的上游正确性/JSON 检查。验证发布后，工作流仅保留最新发行版和标签。

## 相关链接

- [github仓库](https://github.com/ARMoir/PY86)
