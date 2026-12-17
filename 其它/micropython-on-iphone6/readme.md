# 在 iPhone 6 上裸机运行 MicroPython

来自：https://github.com/orgs/micropython/discussions/20132

也许你抽屉深处就有一台，而且很可能像我的一样早已遗忘。屏幕坏了但其他部分还能用，因为无法更新操作系统、已经 12 年了，正等着被处理掉……

一个想法：直接在 Orchard Linux 内核和 BusyBox 上运行独立的 MicroPython 用户空间！

没有桌面、系统或其他任何东西，感觉几乎就是裸机 MicroPython，但运行在 iPhone 上！GC 报告 948MB 中有 700MB 空闲，我那台 64GB iPhone 的磁盘空间几乎有 60GB 😄 。

![](https://cdn-blog.adafruit.com/uploads/2026/12/x-1.gif)

多亏了 Claude，很多功能已经可用：触摸、按钮、GPS、WiFi、手电筒、环境光传感器、帧缓冲支持（部分底层函数用 C 编写）、麦克风和扬声器。

我玩得很开心，甚至让 Claude 写了 3 款街机游戏，在 MicroPython 中以相当惊人的速度运行。我让它为各个方向编写滑动操作，所以你实际上可以像普通手机一样使用它——只是蜂窝网络还没工作 😄

视频中你会看到它工作的一些示例。我把所有东西都放在了这里：https://github.com/hoihu/mpy-iphone ，如果你感兴趣的话。

请注意：冷启动是一个繁琐的两步过程：你需要按住电源键和 Home 键 10 秒以上进入 DFU 模式，然后在 PC 上需要引导启动它，它才能真正开机。这当然限制了一些更酷的用例，实在可惜。

