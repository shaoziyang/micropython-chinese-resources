# Proteus 仿真

Proteus 的 micropython 仿真程序，可以快速测试各种传感器、模块、外围设备，以及验证算法。

**项目地址**：
- [github](https://github.com/shaoziyang/proteus-program-for-micropython)
- [gitee](https://gitee.com/shaoziyang/proteus-program-for-micropython)

**注意**:
- 需要 Proteus 8.17 sp4 或更高版本。
- 仿真不能完全代替实际硬件。

---


## 显示

### LCD1602

LCD 16x2 字符型液晶

![](lcd1602.gif)


### I2C LCD1602

I2C 接口的 LCD1602 液晶模块。

![](i2c_lcd1602.gif)


### LCD1602 大字体

在 LCD1602 上显示大字体数字。


![](lcd1602_bigdigit.gif)


### LCD1602_595

使用 74HC595 驱动 LCD1602，速度比 I2C 快很多

![](lcd1602_595.gif)

### MAX7219

MAX7219 驱动 8x8 LED点阵。

![](max7219.gif)


### MAX7219 x 4

4 个 max7219 级联。

![](max7219x4.gif)


### I2C OLED 128x64

I2C 接口 OLED 128x64 模块

![](oled_12864_i2c.gif)


### I2C OLED ASC

I2C 接口 OLED 128x32 多字体显示

![](oled_i2c_asc.gif)


### neopixel

NeoPixel/WS2812 灯带.

![](neopixel.gif)


### neopixel 16x16 点阵

NeoPixel/WS2812 16x16 点阵显示屏，交错方式。支持4个方向，内置两种字体（可扩展）。

![](n16x16_matrix.gif)


### TM1637

数码管驱动。

![](tm1637.gif)



## 传感器

### bmp180

数字气压计。

![](bmp180.gif)


### bmp280

数字气压计。

![](bmp280.gif)


### bme280

温湿度、气压传感器。

![](bme280.gif)


### hcsr04

HC-SR04 超声波测距模块。

![](hcsr04.gif)


### INA219

26V 12位 I2C 接口电流传感器。

![](ina219.gif)


### NTC

NTC 热敏电阻。

![](ntc.gif)


### sht21

温湿度传感器。

![](sht21.gif)


### si7021

温湿度传感器。

![](si7021.gif)



## RTC

### DS1302

带有 31 字节 RAM 的实时时钟/日历。

![](ds1302.gif)


### DS1307

实时时钟。

![](ds1307.gif)


### DS3231

高精度 I²C 接口实时时钟。

![](ds3231.gif)


### PCF8563

实时时钟。

![](pcf8563.gif)



## Misc

### buzzer

无源蜂鸣器

![](buzzer.jpg)


### MCP401x

数字电位器。

![](mcp401x.gif)


### AT24C32

AT24 系列 eeprom。

![](at24c32.gif)


### GNSS

极简 GPS/GNSS NMEA-0183 协议解析

![](gnss.gif)


### SingleLineDataTrans

使用一个 GPIO 在多个mcu之间传输数据。

![](singlelinedatatrans.gif)    
