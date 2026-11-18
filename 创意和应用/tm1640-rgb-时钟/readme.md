# TM1640 RGB 时钟

![](01-product.webp)

一个用于 CAI-274-V4.3 的 WiFi/NTP 时钟。TM1640 驱动所有 LED；ESP32-S2 仅驱动 TM1640 的时钟线和数据线。

CAI-274-V4.3 原本是为 STC8G1K17 微控制器设计的。在本构建中，一块 ESP32-S2 Mini 被接线到 STC8G1K17 的焊盘上，接管了这一角色。

 
## 硬件 
- **PCB：** CAI-274-V4.3 
- **MCU：** ESP32-S2 Mini（ESP32-S2FNR2，4 MB Flash，2 MB PSRAM），接线至 STC8G1K17 封装/焊盘 
- **显示驱动：** TM1640，16 栅极 x 8 段，5 V 供电 
- **RTC：** DS1302 带电池备份，5 V 供电 
- **逻辑电平：** PCB VDD = 5 V，来自 ESP32-S2 VBUS；ESP32-S2 I/O = 3.3 V 
- **固件：** MicroPython 1.29.0 
 
 
## 引脚分配 

![](02-schematic.webp)

CAI-274-V4.3 板的原理图。 

| 信号                  | 线色 | STC8G1K17 焊盘 | ESP32-S2 引脚 | 备注                      |
|:----------------------|:-----|:---------------|:--------------|:--------------------------|
| TM1640 `CLK` / `SCLK` | 紫色 | **1**          | **GPIO4**     | 位翻转（Bit-banged）时钟  |
| TM1640 `DIN`          | 棕色 | **2**          | **GPIO5**     | 从 ESP32 到 TM1640 的数据 |
| DS1302 `CE` / `RST`   | 黄色 | **5**          | **GPIO6**     | 已连接                    |
| DS1302 `I/O` / `DAT`  | 橙色 | **13**         | **GPIO7**     | 已连接，已启用内部上拉    |
| DS1302 `SCLK`         | 蓝色 | **7**          | **GPIO8**     | 已连接                    |
| VDD                   | 红色 | **6**          | VBUS          | PCB VDD = 5 V             |
| GND                   | 黑色 | **8**          | GND           | 共地                      |
| 未来 1-Wire 传感器    |      |                | GPIO9         | 留空                      |

这些引脚在典型的 ESP32-S2 板上是安全的。它们不是启动配置引脚，不是原生 USB，不是 SPI Flash/PSRAM，不是 UART0 控制台，也不是 JTAG。 
ESP32-S2 上应避免使用的引脚： 
- GPIO0、GPIO45、GPIO46：启动配置 
- GPIO19、GPIO20：原生 USB D-/D+ 
- GPIO26-GPIO37：许多模块上的 SPI Flash/PSRAM 
- GPIO39-GPIO42：JTAG 
- GPIO43、GPIO44：UART0 控制台 

![](03-cai-274-v4.3.webp)

CAI-274-V4.3 上的当前点对点接线。 

## 接线 
下方的 STC8G1K17 焊盘编号是 CAI-274-V4.3 PCB 上 ESP32-S2 Mini 所连接的焊盘。 
### TM1640 显示驱动 
| TM1640 引脚    | 线色 | STC8G1K17 焊盘 | ESP32-S2 引脚 | 备注       |
|:---------------|:---|:---------------|:--------------|:---------|
| `CLK` / `SCLK` | 紫色 | 1              | GPIO4         | 3.3 V 逻辑 |
| `DIN`          | 棕色 | 2              | GPIO5         | 3.3 V 逻辑 |
| `VCC`          | 红色 | 6 (VDD)        | VBUS (经 VDD) | 5 V 供电   |
| `GND`          | 黑色 | 8              | GND           | 共地       |

TM1640 的 GRID/SEG 输出连接到显示屏；LED 不需要其他 ESP32 引脚。

### DS1302 RTC 
| DS1302 引脚   | 线色 | STC8G1K17 焊盘 | ESP32-S2 引脚 | 备注           |
|:--------------|:-----|:---------------|:--------------|:-------------|
| `CE` / `RST`  | 黄色 | 5              | GPIO6         | 3.3 V 逻辑     |
| `I/O` / `DAT` | 橙色 | 13             | GPIO7         | 3.3 V 内部上拉 |
| `SCLK`        | 蓝色 | 7              | GPIO8         | 3.3 V 逻辑     |
| `VCC2`        | 红色 | 6 (VDD)        | VBUS (经 VDD) | 5 V 供电       |
| `VCC1`        |      | 电池座 +       |               | 尚未安装电池   |
| `GND`         | 黑色 | 8              | GND           | 共地           |

S2 Mini 的 VBUS/GND 也通过红线和黑线连接到 PCB 的 5 V/GND 电源。

### 电源注意事项 
PCB VDD 电源轨为 **5 V**，由 ESP32-S2 Mini 的 **VBUS** 引脚供电，因此 TM1640 和 DS1302 由 5 V 供电。ESP32-S2 Mini 使用 **3.3 V I/O**； `CLK`、 `DIN`、 `RST`/ `CE`、 `I/O` 和 `SCLK` 直接连接到 ESP32-S2。 

## 文件 
|                   文件    |                                                        用途    |
|:----------------------------|:-----------------------------------------------------------------|
|            `main.py`    |                                               启动时钟；开机自动运行    |
|         `install.py`    |                         主机端安装程序；使用 `uv run install.py` 运行    |
|          `config.py`    |                                                  引脚、颜色、亮度    |
|         `secrets.py`    |                           WiFi SSID/密码（被 `.gitignore` 排除）    |
| `secrets.example.py`    |                                          `secrets.py` 的模板    |
|          `tm1640.py`    |                                             位翻转 TM1640 驱动    |
|         `display.py`    |                                              段码字体和栅极/颜色映射    |
|          `ds1302.py`    |                                      带总线检测的 DS1302 RTC 驱动    |
|       `melbourne.py`    |                                     澳大利亚/墨尔本 AEST/AEDT 规则    |
|         `weather.py`    |                                         Open-Meteo 当前温度获取    |
|        `selftest.py`    |                                       显示、冒号、PM 和沙漏 LED 自检    |

## 显示映射 
- 数字 1-4 为 RGB：GRID1/2/3 = 数字 1 的 R/G/B，GRID4/5/6 = 数字 2，GRID7/8/9 = 数字 3，GRID10/11/12 = 数字 4。 
- GRID14/15 是温度的十位和个位数字。 
- GRID13 是特殊的百位和指示 LED： 
    - SEG1 + SEG2 = 构成百位 `1` 的 b 和 c 段 
    - SEG3 = 华氏度 
    - SEG4 = 摄氏度 
    - SEG5 = 星期几 
    - SEG6 = 月份中的日期 
    - SEG7 = 沙漏 LED 
    - SEG8 = 未连接 
- 对于主时钟数字，SEG1-SEG7 是位 0-6 中的 a-g。 
- SEG8 是 GRID1-3 和 GRID4-6 上的秒冒号，以及 GRID7-9（数字 3）上的 PM LED。 
- 冒号以亮 0.5 秒 / 灭 0.5 秒闪烁。在 12 小时模式下，PM LED 在下午亮起，上午保持熄灭。 
 
时钟可以显示 12 或 24 小时制，由 `config.py` 中的 `USE_24_HOUR` 选择。10 点之前的小时前导零被消隐，因此 09:13 显示为 ` 913`。小时和分钟默认使用相同颜色（ `HOUR_COLOR`，其中 `MINUTE_COLOR = HOUR_COLOR`）。秒冒号由 GRID1-6 上的 SEG8 构成；GRID7-9 上的 SEG8 是 PM LED。温度来自 Open-Meteo。 

## 配置 
编辑 `config.py`： 
 
```python
USE_24_HOUR = True          # True = 24 小时制，PM LED 关闭
HOUR_COLOR = "cyan"
MINUTE_COLOR = HOUR_COLOR
COLON_COLOR = HOUR_COLOR
COLON_BLINK = True
PM_COLOR = "red"            # red, green, blue, or white
TEMP_UNIT = "C"             # "C" 或 "F"
TEMP_C_SEGMENT = 4          # GRID13 SEG4
TEMP_F_SEGMENT = 3          # GRID13 SEG3
TEMP_DEGREE_SEGMENT = None  # 没有单独的度数符号 LED
HOURGLASS_SEGMENT = 7       # 时间同步前闪烁
TM1640_BRIGHTNESS = 7       # 0..7

SYNC_MAX_AGE_SECONDS = 7 * 24 * 60 * 60
WEATHER_LATITUDE = -37.8136     # 墨尔本
WEATHER_LONGITUDE = 144.9631
WEATHER_UPDATE_SECONDS = 15 * 60
WEATHER_RETRY_SECONDS = 60
WEATHER_TIMEOUT_SECONDS = 10

```
时钟使用 **澳大利亚/墨尔本** 时间。 `melbourne.py` 自动在 AEST（UTC+10）和 AEDT（UTC+11）之间切换： 
- 夏令时于 10 月第一个星期日 AEST 02:00 开始。 
- 夏令时于 4 月第一个星期日 AEDT 03:00 结束。 
 
DS1302 和 NTP 都存储 UTC；墨尔本偏移仅在显示时间时应用。 

### 移植到其他时区 
`melbourne.py` 是唯一包含时区规则的地方。它暴露： 
 
```python
def utc_offset_hours(utc_tuple):
    ...

```
`utc_tuple` 是来自 `time.gmtime()` 的 UTC 元组。返回该时刻的偏移小时数，例如 `10`、 `11`、 `-5` 或 `5.5`。 
要移植时钟： 
1. 将 `melbourne.py` 复制为新模块，例如 `timezone.py`。 
2. 用你所在地区的规则替换 DST 规则。 
3. 更改 `main.py` 中的导入： 
     
    ```python
    from timezone import utc_offset_hours
  
    ```
4. 保持 NTP 和 DS1302 为 UTC。不要在 RTC 中存储本地时间。 
5. 显式测试转换时刻。 
 
对于固定偏移时区，模块可以很简单： 
 
```python
def utc_offset_hours(utc_tuple):
    return 10

```
对于 DST，在 UTC 中计算转换。墨尔本模块使用： 
- DST 于 10 月第一个星期日 AEST 02:00 开始，即前一个星期六 UTC 16:00。 
- DST 于 4 月第一个星期日 AEDT 03:00 结束，同样是前一个星期六 UTC 16:00。 
 
北半球时区通常在一年的中间有 DST，因此比较顺序不同。注意转换时间是按标准时间还是夏令时指定的。 
像印度（UTC+5:30）这样的分数偏移可以工作，因为 `main.local_now()` 将偏移转换为整秒。 
NTP 在后台线程中运行，超时为 5 秒（ `NTP_TIMEOUT_SECONDS`），因此同步时显示和沙漏 LED 会继续更新。 
WiFi 凭据位于 `secrets.py` 中： 
 
```python
WIFI_SSID = "your-network"
WIFI_PASSWORD = "your-password"

```
`secrets.py` 列在 `.gitignore` 中，因此如果你将此项目置于 git 下，它不会被提交。使用 `secrets.example.py` 作为模板。 

## 天气 
室外温度来自 **Open-Meteo**，它是免费的且不需要 API 密钥。 `weather.py` 每 15 分钟为配置的纬度/经度（默认为墨尔本）请求当前温度。 
- 如果获取失败，最后一次成功的读数会保留在显示屏上。 
- 如果从未获取过读数，显示屏显示 `ER`。 
- 请求在 10 秒后超时，因此糟糕的网络不会冻结时钟。 
- 不使用 ESP32-S2 的内部温度传感器。 
- `TEMP_UNIT` 为数值和 GRID13 的 C/F LED 选择摄氏度或华氏度。 
 
当时钟没有有效时间时，**沙漏 LED**（GRID13 SEG7）以亮 0.5 秒 / 灭 0.5 秒闪烁。一旦 NTP 同步，或恢复了有效的 DS1302 时间，它就会停止。如果在 `SYNC_MAX_AGE_SECONDS`（7 天）内没有 NTP 同步成功，即使 DS1302 仍在运行，它也会再次开始闪烁。最后一次成功的 NTP 同步时间存储在 `/last_ntp_sync` 中，因此此检查在重启后仍然有效。 
早于 2024 年的 DS1302 时间被视为未设置（例如在没有电池的情况下断电后），因此沙漏会持续闪烁，直到 NTP 提供真实时间。 

## DS1302 RTC 
DS1302 的接线列在上方 **接线** 部分。它在启动时自动检测；无需启用标志。 
DS1302 的 I/O 线需要上拉。此驱动启用了 ESP32-S2 的内部上拉，因此此构建不需要外部电阻，尽管外部 10 kOhm 上拉更可靠。 
DS1302 存储 UTC。成功 NTP 同步后，时钟将 UTC 写入 DS1302；如果启动时 WiFi/NTP 不可用，它从 DS1302 恢复时间。墨尔本偏移仅在显示时应用。 
没有备用电池时，DS1302 在移除 VCC2 时会重置。固件将早于 2024 年的 DS1302 时间视为未设置，因此沙漏 LED 会持续闪烁，直到 NTP 提供有效时间。 

## 相关链接

- [github 仓库](https://github.com/johnlr/mpy-tm1640-clock)
