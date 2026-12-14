# Chatty 的 Matrix 节点

一个同时作为 Chatty 网络节点的月亮时钟。

* **一个卡片库**，它会轮换显示各张卡片，每张卡片显示各自的秒数，由 `secrets.py` 中的一行设置（`"cards": "clock:20, news, tide:8, ..."`，参见 `chatty_cards.py`）。当前没有内容可显示的卡片会被跳过。
  * `clock`：时间、日期、月亮的图像和亮面比例（Phil Burgess 的 Moon Phase Clock 布局），月升/月落一行与日出/日落（带一个小太阳图像）轮流显示。WiFi 信号格位于月亮图像的角落。月亮和太阳在板上计算（`chatty_moon.py`）：无需网络服务，位置信息从不离开设备。
  * `news`：天气预警（滚动显示）、一次闪电（英里数、几分钟前）、当前降雨（及总量）或即将到来的降雨（概率和小时）。
  * `tide`：下一次高潮或低潮、其时间和高度，带上升或下降箭头，来自 NOAA 的免费潮汐服务。Chatty 在其 Pi 上获取（她的设置中的 `CHATTY_TIDE_STATION`，chatty-node 的 `node_feed.py`）并发布到 `chatty/tides`：板子不发起网络请求，因为网络库与 MQTT 放在一起内存不够。其时钟来自 WiFi 芯片的时间服务器，或来自 Chatty 的 `chatty/clock`。
  * `greenhouse`：温度、干燥 / 正常 / 湿润，以及土壤湿度百分比。
  * `roll`：点名，每个节点一个点：绿色在线，红色安静，琥珀色表示已正常告别（重启或关机）且尚未回来。
  * `sun`：今天的日出、日落以及白昼时长。
* **龙卷风警告：**优先于所有卡片。整个面板变成闪烁的红色 TAKE COVER 标志，滚动显示结束时间，以全亮度显示，直到 Chatty 的警告列表将其移除。按钮、闪光和涟漪都会等待。
* **闪电**会用黄色闪电闪烁面板；**雨量计翻转**会在面板上产生蓝色涟漪；**下雨**时蓝色雨滴会落在月亮上。
* **夜间**（22:00 至 7:00）：文字变暗。
* **按钮：**UP = 立即切换到下一张卡片，DOWN = 返回时钟并保持 2 分钟。
* **网络上：**每分钟发送心跳 `chatty/nodes/matrix/status`，带上其 WiFi 信号（`rssi`，dBm；遗嘱消息为 "offline"），并在 `chatty/nodes/matrix/data` 上发布月亮、WiFi（`rssi`、`bars`）和下一次潮汐，两者均保留。只读：它从不向任何人发送命令。

查找 Chatty：开发板无法使用 Tailscale 或 `chatty-node.local`，因此它会尝试上次成功的地址、她 `chatty/hub` 笔记中的家庭地址（保存在内存中）、然后 `secrets.py` 中的 `mqtt_hosts`、最后是 `chatty-node`。

## 文件（将 `CIRCUITPY/` 中的所有内容复制到驱动器）

| 文件 | 作用 |
|---|---|
| `code.py` | 启动文件 |
| `chatty_matrix.py` | 应用：按钮、网络、心跳、龙卷风 |
| `chatty_library.py` | 卡片库的工作：下一张卡片、构建各卡片、潮汐 |
| `chatty_cards.py` | 来自 secrets.py 的卡片行、WiFi 信号格、太阳卡片（已测试） |
| `chatty_screen.py` | 时钟布局、卡片、龙卷风画面、闪光、雨 |
| `chatty_panels.py` | 点名、闪电和涟漪、日出图像、WiFi 信号格 |
| `chatty_tide.py` | Chatty 的潮汐新闻 -> 潮汐卡片（已测试） |
| `chatty_net.py` | WiFi（ESP32）和 MQTT，旧版或新版 Adafruit 库 |
| `chatty_news.py` | MQTT 新闻 -> 卡片（已在电脑上测试） |
| `chatty_moon.py` | 月相、月升、月落、日出、日落（已测试） |
| `chatty_clock.py` | 时区和夏令时（已测试） |
| `chatty_hub.py` | 查找 Chatty 的板子（已测试） |
| `chatty_art.py` | 9x9 卡片图像 |
| `chatty_bits.py` | 设置、毫秒时钟、调暗 |
| `chatty_text.py` | 文本：仅从 BDF 字体中提取所需的字母，卡片使用内置终端字体 |
| `secrets_example.py` | 要添加到 secrets.py 的设置 |

保留 Moon Phase Clock 自带的 `fonts/` 和 `moon/` 文件夹。不使用原版的启动画面图像。来自与 CircuitPython 版本匹配的 Adafruit 库包：`adafruit_minimqtt`、`adafruit_connection_manager`、`adafruit_ticks`、`adafruit_esp32spi`，以及 `adafruit_lis3dh` + `adafruit_bus_device`（仅在未设置 `rotation` 时需要）。文本由 `chatty_text.py` 绘制，因此不需要 `adafruit_display_text` 和 `adafruit_bitmap_font`（它们可以留在 `lib` 中：从不被加载）。


## 相关链接

- [github仓库](https://github.com/vcampos2017/matrix-node)

