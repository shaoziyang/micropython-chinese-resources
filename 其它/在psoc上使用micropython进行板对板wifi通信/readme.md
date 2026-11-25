# 在 PSOC™ 上使用 MicroPython 进行板对板 WiFi 通信

将一块 PSOC™ 6 AI 变成一个用于 PSOC™ Edge 的 Wi-Fi 遥控器，使用 MicroPython——无需路由器。

![](01.webp)

**简介**

许多项目需要一块微控制器远程控制另一块：一个手持单元来开关灯、一个触发执行器的传感器节点，或一个向控制器发送命令的仪表板。

在这个专业技巧中，一块 PSOC™ 6 AI 套件充当 WiFi 遥控器，一块 PSOC™ Edge E84 AI 套件充当接收器。按下 PSOC 6 上的用户按钮会切换 PSOC Edge 上的 USER_LED1。PSOC 6 上的 LED 会镜像遥控 LED 的状态，因此你总能看到另一块板子在做什么。

两块板子都运行 MicroPython，因此你可以实时更改和测试代码，无需编译步骤。

**工作原理**

PSOC Edge 打开自己的 WiFi 网络（接入点），名为 PSOC-Edge-E84-WiFi，并在 UDP 端口 5005 上监听。无需外部路由器。

- PSOC 6 作为站点加入此网络并发送简短的文本命令。
- Edge 执行命令并回复新的 LED 状态。PSOC 6 在自己的 LED 上显示此状态。

![](02.webp)


**协议**

协议是 UDP 上的纯文本——易于阅读、调试和扩展：

-	`toggle` – 切换 LED 开/关 → 回复 `on` / `off`
-	`on` – LED 开 → 回复 `on`
-	`off` – LED 关 → 回复 `off`
-	`state` – 不执行任何操作，仅报告 → 回复 `on` / `off`
-	`ping` – 不执行任何操作（心跳） → 回复 `on` / `off`

UDP 在这里很合适：每条命令都是一个小数据包，无需管理连接，并且每条命令都会得到回答，因此发送方知道它已到达。


**完整说明**

https://www.hackster.io/Infineon_Team/board-to-board-wifi-communication-with-micropython-on-psoc-044bc4
