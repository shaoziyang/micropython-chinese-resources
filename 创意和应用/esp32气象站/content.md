# ESP32 气象站

一个桌面气象站：一块运行 MicroPython 的 ESP32 读取温度、湿度、气压和降雨，并在局域网内提供一个实时图表的网页面板。当下雨时，蜂鸣器和 LED 会响/亮，可以通过面板或停止按钮将其关闭。

## 网页面板

![](esp32气象站-panel.webp)

## 功能

- 读取 DHT11（温度和湿度）、通过 I2C 读取 BMP180（气压）以及读取 YL-38（降雨）。
- 提供 `index.html` 和一个 `/data` JSON 端点，面板每 5 秒查询一次。
- 用 Chart.js 绘制最近 50 次读数，并记录每次降雨开始的时间。
- `/control?buzzer=toggle` 和 `/control?led=toggle` 启用或禁用报警。

## 电路图

![](esp32气象站-diagrama.webp)

![](esp32气象站-circuito.webp)


## 相关链接

- [github仓库](https://github.com/Cracksmity/estacion-meteorologica-esp32)
