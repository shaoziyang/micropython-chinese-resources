# Pico Pipette

一款轻量级基于网页的 micropython 编辑器，适用于 Rapsberry Pi Pico。

在网页浏览器中为运行 MicroPython 的 Raspberry Pi Pico 进行编程、调试和管理，无需安装任何软件。它面向正在学习 MicroPython 的初学者、教授他们的老师，以及希望在自己的课程页面中嵌入“在你的 Pico 上运行”编辑器的课程作者。

![](pico-pipette.webp)

## 入门

- **两分钟教程**：让 LED 闪烁，并了解错误是如何显示的
- **五分钟教程**：停止一个程序，查看其内部状态，并让它在上电时运行
- **视频**：一分钟了解 Pipette，以及跳转到定义

## 嵌入到你自己的页面中

一个 script 标签就能为任何页面提供一个带“运行”按钮的编辑器：
```js
<script type="module" src="https://cdn.jsdelivr.net/npm/pico-pipette/src/pico-pipette.js"></script>
<pico-pipette>print("Hello from the Pico")</pico-pipette>
```

## 相关链接

- [github 仓库](https://github.com/romilly/pico-pipette)
- [在线使用](https://romilly.github.io/pico-pipette/)
