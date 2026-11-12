# 用语音控制升降的书桌

拨打一个号码，说出书桌该做什么。书桌会移动，停下来后语音会告诉它停在什么位置：

> 书桌：喂？你：下降十。书桌：好的。（书桌下降几秒钟）书桌：完成。82 厘米。

它也能听懂“站”“坐”“调到 100”以及保存的配置文件（“把我的高度保存为 Anna”“Anna 的高度”“有哪些配置文件”）。

不需要高度传感器，也不需要改动书桌的电子设备：一个继电器并联在书桌的上升和下降按钮上，“按住按钮”该段距离所需的毫秒数。位置由校准后的运行时间推算得出，并且每次书桌运行到限位时都会归零。

## 工作原理

![](arkitektur.svg)

架构：电话 → 46elks 号码 → websocket 号码 → 桥接 → ElevenLabs 代理 → 服务器工具 → 服务器 ← 长轮询 ← ESP32 → 继电器 → 书桌

1.  你拨打一个普通的 46elks 号码。它将通话转接（使用 connect 的 voice_start）到一个 46elks websocket 号码。
2.  websocket 号码向桥接（brygga/）打开一个 websocket，桥接会检查你从瑞典号码拨入，然后将音频连接到 ElevenLabs Conversational AI 代理。
3.  代理解释你所说的内容并调用一个服务器工具——一个针对服务器（server/）的 webhook，受共享密钥保护。
4.  服务器将厘米换算为毫秒，并将任务放入队列。调用保持打开，直到书桌运行完毕。
5.  ESP32（esp32/）长轮询服务器，取回任务，精确吸合继电器 N 毫秒并报告完成。
6.  服务器用一句话（“完成。82 厘米。”）响应等待中的调用，代理在同一次通话中朗读出来。服务器从不主动拨出。

|部分|技术|职责|
|--|--|--|
|server/|Flask + SQLite，gunicorn 置于 nginx 之后|号码检查、位置、cm→ms、任务队列、配置文件、管理页面|
|brygga/|Python websockets|46elks 通话 ↔ ElevenLabs 代理、重采样 24 kHz ↔ 16 kHz|
|brygga/agent.py|ElevenLabs API|创建/更新代理、工具和密钥|
|esp32/|ESP32-C3 SuperMini 上的 MicroPython|长轮询、精确运行继电器 N 毫秒、联锁|
|checks/verify.py, brygga/verify_brygga.py|Python，除依赖外无其他要求|可执行需求，部署时联锁|
|deploy/|bash、systemd、nginx、certbot|在自有 Linux 服务器上部署|
|docs/spec.md||验证所证明的需求规格|

## 完整说明：

https://github.com/B2elks/skrivbordscontroller
