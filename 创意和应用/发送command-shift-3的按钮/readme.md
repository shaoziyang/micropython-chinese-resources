# 发送 `Command+Shift+3` 的按钮

DIY 一个专门用来发送 Command+Shift+3 （截屏）的按钮。

![](a-button-that-sends-commandshift3.webp)

> 我的iPad大部分时间都放在支架上。视频、演示文稿、文档，无论工作需要什么。
>
> 这很方便，直到我想捕捉屏幕上的任何东西。将平板电脑从支架上拿下来几秒钟听起来微不足道，但如果我正在录制，会移动相机角度，通常意味着会丢失想要保留的画面。
>
> 苹果公司已经为此提供了硬件快捷方式，电源加音量键。这也意味着抬起或伸手去拿iPad，凭感觉找到按钮，并希望屏幕看起来还是一秒钟前的样子。
>
> 也可以使用蓝牙键盘：Command+Shift+3可以保存整个屏幕。问题是，一个完整的键盘需要很大的桌面空间来容纳三个按键，而这些按键只做一项工作。
>
> 我想要一个按钮进行截图。
>
> 所以我用ESP32-C3做了一个小遥控器。它显示为一个名为Screenshot Remote的键盘，与iPad配对一次，当我按下触摸按钮时，会键入Command+Shift+3。iPad对待它就像对待其他键盘一样：按下一次，捕捉一次。
>
> 所有固件都位于[BT-Keyboard-Screenshot](https://github.com/nunombispo/BT-Keyboard-Screenshot)中的BT_Screenshot.py中。BLE键盘部分来自[MicroPythonBLEHID](https://github.com/Heerkog/MicroPythonBLEHID)：将`hid_services.py`和`hid_keystores.py`复制到脚本所在的电路板上。我没有重写HID，而是连接了一个按钮，教电路板按哪三个键。

## 相关链接

- [完整说明](https://dev.to/devasservice/a-button-that-sends-commandshift3-2k5h)
- [github仓库](https://github.com/nunombispo/BT-Keyboard-Screenshot)
