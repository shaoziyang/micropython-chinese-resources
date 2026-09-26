# ES8311 音频解码器驱动程序

ES8311 低功耗音频编解码器的轻量级 MicroPython 驱动程序，专注于在ESP32类微控制器上使用I2C、I2S和软件生成的MCLK进行可靠的DAC音频播放。

该项目有意保持最小和稳定，提供了干净播放音频所需的核心功能，没有弹出、锁定或时钟问题。

## 特点

- ES8311 DAC回放初始化
- 安全通电和断电顺序
- 通过PWM由软件生成MCLK（无需外部晶体）
- I2C寄存器电平控制
- 音量控制（0–100%）
- 外部扬声器放大器启用引脚
- 专为WAV播放和音调生成而设计
- 与常见的MicroPython I2S播放器兼容

## 尚未实现

此驱动程序目前仅公开ES8311功能集的一个子集。以下功能尚未实现：

- 麦克风输入路径
- ADC配置
- 麦克风/线路输入增益控制
- AGC/ALC
- 混合器路由
- DSP和噪声抑制功能

代码结构允许以后通过扩展寄存器接口添加这些功能。

## 目标平台

- ESP32
- ESP32-S2
- ESP32-S3

语言：MicroPython  
接口：I2C、I2S、PWM（MCLK）

## 硬件要求

- ESP32系列微控制器
- ES8311音频编解码模块
- 外部扬声器放大器（如果需要）
- 扬声器或耳机

## 连线

**ES8311连接**

| ES8311 引脚 | ESP32 引脚	| 说明 |
| --- | --- | --- |
| SDA | GPIO 5 | I2C 数据 |
| SCL | GPIO 4 | I2C 时钟 |
| MCLK | GPIO 6 | 主时钟 (PWM) |
| BCLK | GPIO 14 | I2S 位时钟 |
| LRCK | GPIO 12 |  I2S 字选择 |
| DIN | GPIO 11 | I2S 数据 |
| AMP_EN | GPIO 9 | 扬声器运放使能 |

## 软件需求

- MicroPython固件包含：
  - `machine.I2C`
  - `machine.PWM`
  - `machine.I2S`
- 启用I2S的ESP32固件构建
- 存储在设备文件系统上的WAV文件

## 使用方法

**ES8311 初始化**
```python
from es8311 import ES8311
# ==================================================
# ES8311 CODEC CONFIGURATION
# ==================================================
codec = ES8311(scl=4, sda=5, mck=6, rate=32000)
codec.power_on()
codec.set_volume(70)
```

**基本用法**
```python
from es8311 import ES8311
# ==================================================
# ES8311 CODEC CONFIGURATION
# ==================================================
codec = ES8311(scl=4, sda=5, mck=6, rate=32000)
codec.power_on()
codec.set_volume(70)

    # ======= I2S CONFIGURATION =======
SCK_PIN = 14
WS_PIN = 12
SD_PIN = 11
I2S_ID = 0
BUFFER_LENGTH_IN_BYTES = 40000

import time
from machine import Pin
from wavplayer import WavPlayer
wp = WavPlayer(
    id=I2S_ID,
    sck_pin=Pin(SCK_PIN),
    ws_pin=Pin(WS_PIN),
    sd_pin=Pin(SD_PIN),
    ibuf=BUFFER_LENGTH_IN_BYTES,
)

wp.play("music-16k-16bits-mono.wav", loop=False)
time.sleep(10)  # play for 10 seconds
 # continue playing to the end of the WAV file
codec.power_off()
from machine import SPI, Pin, PWM, ADC, RTC, deepsleep
deepsleep()
```

**音量控制**
```python
codec.set_volume(50)   # 0–100%
```

## 相关链接

- [github仓库](https://github.com/raptor09010/Micropython-ES8311-Library)
