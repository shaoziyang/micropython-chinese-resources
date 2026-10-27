# 网红留言板

![](网红留言板.webp)

手机信号塔倒塌了。停电了。LoRa网状无线电继续工作！

这是一个离网留言板。它监听通过LoRa网状网络发送的消息，并在4.2英寸三色电子墨水显示器上显示。没有互联网，没有手机服务，也不需要订阅！

消息通过915MHz无线电从运行Meshtastic的任何节点到达。最新消息以粗体红色显示，因此它可以在整个房间内阅读，而较旧的消息则会在其下方变为黑色。

E-ink在没有任何动力的情况下保持其图像。显示器只在重新绘制时才汲取电流，因此它在2000mAh电池上可以运行一天多。

顶部的按钮可循环显示三个视图。天气视图显示三天预报、日出+日落时间和当前月相；消息视图列出了网格中的内容；节点视图显示了收到的每个无线电，按信号强度排序。

这款功能齐全的信息板还可以读取连接到Feather ESP32-S3上STEMMA QT接口的STCC4和SHT41传感器的二氧化碳、温度和湿度。这些读数沿着屏幕顶部电池电量旁边显示，并带有估计的运行时间。

使用[Adafruit CircuitPython MeshFruit](https://github.com/adafruit/Adafruit_CircuitPython_Meshfruit)（为该项目编写的库）对消息进行解码。它只接收，监听网格，但从不传输，因此它不会出现在任何人的节点列表中。


**原理图**
![](网红留言板-sch.webp)

## 相关链接

- [项目说明](https://learn.adafruit.com/meshfruit-message-board?view=all)
- [github 代码](https://github.com/adafruit/Adafruit_Learning_System_Guides/blob/main/MeshFruit_EInk_Message_Board/code.py)
