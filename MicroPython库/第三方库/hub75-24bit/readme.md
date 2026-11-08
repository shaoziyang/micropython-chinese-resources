# HUB75 MicroPython LED 矩阵驱动

一个用于 Hub75 LED 矩阵面板（64x64）的 MicroPython 库

这是一个面向 HUB75 类型 RGB LED 矩阵（64x64）的 MicroPython 驱动。它具有以下特性：

- 使用 8 位二进制编码调制（BCM）实现完整的 24 位色彩支持
- 借助 PIO 和三重缓冲实现硬件加速绘图
- BMP 加载（24/32 位），支持透明度和伽马校正
- BDF 字体和自定义字体渲染
- 支持 3D OBJ 带纹理模型，包含逐面法线和关键帧动画
- 支持 Catmull-Rom 样条插值
- 粒子发射系统（简单版）
- 面向 BMP 和帧缓冲区的高级混合模式（正片叠底、滤色、叠加等）
- BDF 字体、自定义 mfont 格式、文字特效和跑马灯滚动文字

本驱动利用树莓派 Pico 的 PIO 和多核特性来提升性能。一个核心按照 BCM 时序向显示屏发送数据，另一个核心则空闲出来，用于库的所有绘图操作。

https://github.com/andycrook/Hub75-24bit
