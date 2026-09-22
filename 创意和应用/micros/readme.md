# ![](logo_mini.png) micrOS

支持 Wi-Fi 的 MicroPython 电路板本地优先自动化平台。

构建一个网络控制的灯，通过Socket/HTTP读取传感器，或者让一个板触发另一个板。micrOS 将兼容的 Wi-Fi 微控制器转变为可编程自动化节点，而无需所需的云服务。

用 MicroPython 编写硬件行为；micrOS处理网络、配置、后台作业、调度、中断和更新（USB、OTA）。

> micrOS是MicroPython MCU的网络可寻址边缘应用程序平台，围绕动态可加载的插件架构构建。

![](web.webp)

设备上的web UI：REST控制台、配置、应用程序控件和文件管理。当设备有足够的内存时，它会自动启用。

## 为什么选择micrOS？

- **一个函数，多种使用方法**。`LM_*.py` 加载模块中的公共函数可从 shell、REST API、进度、中断和后台工作调用。
- **本地控制**。客户端通过 Wi-Fi 直接连接到节点。不需要云帐户或始终在线的服务器；时间和日出/日落查找使用外部服务。
- **包括可以构建的运行时**。STA/AP网络、NTP/RTC、引脚映射、异步任务、OTA更新和设备到设备命令。
- **只装载你需要的东西**。模块按需 import 并保持驻留状态。可用的内存决定了你能组合的数量。

## 这是给谁的？

对于想要可重用设备基础设施的MicroPython开发人员，构建本地自动化的制造商，添加传感器或执行器的硬件实验者，以及通过套接字或ESP-NOW连接多个节点的开发人员。

| 灯环 | 机械臂 | RGB + CCT 照明 |
| - | - | - |
| ![](ringlamp.gif) | ![](roboarm.gif) | ![](rgb_cct.gif) |
| 为24像素的NeoPixel灯生成控制。 | 由Wi-Fi控制的伺服应用和激光猫玩具。 | 全彩和可调谐的LED控制节点。 |

## 开始使用micrOS

你只需要三个想法：一个运行micrOS电路板的**节点**；**DevToolKit**从您的计算机安装并连接到它；**负载模块**是电路板上的Python应用程序。使用现有应用程序不需要了解运行时内部。

在开始之前，请准备好兼容的Wi-Fi MicroPython电路板、USB数据线、计算机和Wi-Fi凭据。

在macOS、Linux或Windows上使用DevToolKit部署第一个节点。从GUI开始；CLI支持交互式使用和自动化。

![](pipy.webp)

## 相关链接

- [github](https://github.com/BxNxM/micrOS)
- 文档
  - [配置和自动化参考](https://github.com/BxNxM/micrOS/blob/master/docs/CONFIGURATION_REFERENCE.md)
  - [硬件、内存和引脚图指南](https://github.com/BxNxM/micrOS/blob/master/docs/HARDWARE_GUIDE.md)
  - [架构](https://github.com/BxNxM/micrOS/blob/master/micrOS/ARCHITECTURE.md)
  - [开发、shell使用和加载模块](https://github.com/BxNxM/micrOS/blob/master/micrOS/MODULE_GUIDE.md)
  - [MicroPython固件](https://github.com/BxNxM/micrOS/blob/master/micrOS/micropython/README.md)
  - [网关部署](https://github.com/BxNxM/micrOS/blob/master/env/docker/README.md)
  - [项目路线图和发布历史](https://github.com/BxNxM/micrOS/blob/master/docs/PROJECT_HISTORY.md)
  - [商业愿景](https://github.com/BxNxM/micrOS/blob/master/docs/BUSINESS_VISION.md)
  - [贡献](https://github.com/BxNxM/micrOS/blob/master/CONTRIBUTING.md)
  - [维护人员操作](https://github.com/BxNxM/micrOS/blob/master/docs/MAINTAINER_OPERATIONS.md)
