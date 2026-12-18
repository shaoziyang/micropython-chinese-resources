# CircuitPython 开发者的瑞士军刀 CP Desktop Lab

**CircuitPython 开发者的瑞士军刀。** 将 CircuitPython 作为 Linux、Windows 和 macOS 上的程序运行：supervisor、VM 和 CIRCUITPY 驱动器在你的电脑上运行，终端是串行控制台，窗口是显示器。为开发板编写的代码可以原样运行，使用相同的库，无需开发板，或者通过 USB 适配器或树莓派的排针使用真实引脚，AI 助手也可以运行并检查它编写的代码。

**非官方。** 这是 [adafruit/circuitpython](https://github.com/adafruit/circuitpython) 的一个分支，添加了 [`ports/desktop`](https://github.com/MakerClassCZ/cp-desktop-lab/blob/desktop/ports/desktop)。它并非由 Adafruit 制作或支持。

![](displays.gif)

## 获取

从 Releases 页面下载合适的软件包：Windows x64、Apple 芯片上的 macOS，或 x86_64、aarch64 或 i386 上的 Linux。64 位 Raspberry Pi OS 的树莓派使用 aarch64 版本。解压后从终端启动程序：

```bash
./circuitpython                       # 在 Windows PowerShell 中同样适用；cmd.exe 中用 .\circuitpython
./circuitpython --drive path/to/project
./circuitpython --board-file boards/files/pybadge.toml   # PyBadge 的引脚名称、按钮和 NeoPixel
./circuitpython --board ft232h        # 通过 FT232H 使用真实引脚
```

### 无需开发板试用传感器

软件包中带有 BME280 学习指南的示例及其库。在解压后的文件夹中：

```bash
./circuitpython --drive examples/bme280/CIRCUITPY
```

终端每两秒打印一次 `Temperature: 22.0 C`。会打开两个窗口：显示窗口，以及带有传感器滑块的 **CircuitPython board** 窗口。拖动温度滑块，读数会随之变化。该程序就是在带有真实 BME280 的开发板上会运行的那个程序。

关闭显示窗口即退出。在命令中添加 `--code graph.py` 可将同一传感器以图表形式显示在显示器上。

`./CIRCUITPY` 在首次启动时创建。在 Linux 上，必须安装 SDL2（Debian 和 Ubuntu 上为 `libsdl2-2.0-0`）。如果 macOS 拒绝打开该程序（来自签名之前的软件包），请运行一次 `xattr -dr com.apple.quarantine circuitpython-macos-arm64`。入门指南会带你走完第一个程序、第一个传感器和库。VS Code 扩展在 Marketplace 中名为 CP Desktop Lab：在 VS Code 的扩展视图中搜索即可。

## 在树莓派上

CircuitPython 11 不再支持树莓派的处理器（`broadcom`），因此它不再能替代 Linux 在树莓派上运行。实验室改为作为程序在其上运行：在 64 位 Raspberry Pi OS 上使用 `circuitpython-linux-aarch64` 软件包，用 `--board gpiochip` 使用排针的 GPIO、I2C 和 SPI：

```
./circuitpython --board gpiochip --drive path/to/project
```


## 在购买之前试用元件

虚拟板带有项目所需的各种元件，库包中的库会像驱动真实元件一样驱动它们，因此可以在订购硬件之前先试用想法：

* **27 个 I2C 传感器和驱动模型**：BME280、BMP280、SHT31D、SHT4x、AHT20、SCD40 和 SCD41（CO2）、MCP9808、LIS3DH、LSM6DS33、LIS3MDL、ADXL345 和 ADXL375 加速度计、APDS9960、DS3231 时钟、LC709203F 和 MAX17048 电量计、PCA9685 舵机、seesaw 编码器和土壤传感器、HT16K33 和 IS31FL3741 LED 驱动器、DRV2605 触觉、TSC2007、FT6206 和 CST816 触摸控制器，以及 Crickit。寻找某个驱动的程序会得到它已插入的结果，其数值是板面板上的滑块。
* **显示器**：SPI 上的 ST7789、ILI9341、HX8357、GC9A01 和 ST7735 TFT，I2C 上的 SSD1306 OLED，电子纸，触摸屏。
* **引脚上的元件**：按钮、开关、电位器、LED 和灯、NeoPixel、舵机、旋转编码器、IR 接收器、麦克风和扬声器、DS18B20 温度计、SD 卡、AirLift。

![](panel.gif)

## 让 AI 助手测试自己写的代码

编写 CircuitPython 代码的助手通常无法运行它：它靠猜，而你在开发板上发现错误。通过实验室的 MCP 服务器，它能自行完成整个循环：编写代码、运行、查看它做了什么（控制台、显示、声音、总线流量）、修复并再次运行，在代码到达开发板之前。

* **它运行自己写的东西**，并读取控制台、异常和 REPL。
* **它能看到显示器：** 屏幕以图像形式返回，因此它可以通过看来检查布局或游戏，而开发板的状态以数字形式返回：NeoPixel 颜色、LED、舵机角度。
* **它移动世界：** 它在板面板上按下按钮、转动编码器、设置传感器的温度或 CO2，从而测试办公桌上永远不会出现的用例。
* **它故意搞破坏：** 故障让 I2C 传感器停止响应、Wi-Fi 掉线、服务器拒绝或 SD 卡失败，因此错误处理也能得到测试。
* **它检查开发板会检查的东西：** 开发板的内存限制、仍被占用的引脚、按类型划分的堆、每一次 I2C 和 SPI 传输、播放的声音。
* **它也能在真实硬件上工作：** 相同的工具配合 FT232H、MCP2221A、Pico 或树莓派的排针。

软件包中的 `cp_mcp.py` 是 MCP 服务器，适用于任何会说 MCP 的助手；它只需要 Python 3。Claude Code：

```
claude mcp add circuitpython -- python3 /path/to/package/cp_mcp.py
```

Claude Desktop，在 `claude_desktop_config.json` 中，以项目文件夹作为 `--root`：

```
{"mcpServers": {"circuitpython": {"command": "python3",
  "args": ["/path/to/package/cp_mcp.py", "--root", "/path/to/project"]}}}
```

代码放在项目内的 `CIRCUITPY` 文件夹中。更多：AI 助手。

## 学习 CircuitPython

从没有开发板开始。BME280 的学习指南代码可以原样运行：驱动寻找传感器，虚拟板插入一个并如此说明：

```
virtual: BME280 attached at I2C 0x77 (automatic)
```

其数值是板面板上的滑块，也是 REPL 中的属性：

```
>>> import lab
>>> lab.attached["BME280"].temperature = 30
```

软件包中的 `examples/bme280` 就是带库的那个示例。`lab.parts` 列出程序可以插入的元件；`lab.attach` 和 `lab.detach` 可从 `code.py` 或 REPL 插入和拔出它们（从 Python 插入元件）。在 VS Code 中，扩展可以逐行单步执行代码并显示变量。电脑运行 Python 比开发板快得多，内存也更多：运行实验室一节说明了这会带来什么不同。

## 拥有开发板的创客

比复制到开发板更快地试用代码，并用断点调试：

* **`boards/files/` 中的板文件**（Feather、CLUE、PyBadge、PyGamer、MagTag、MatrixPortal、Circuit Playground、Pico 等）为为开发板编写的代码提供其引脚名称、按钮和 NeoPixel。
* **真实引脚：** USB 上的 FT232H、MCP2221A 或 Raspberry Pi Pico（`--board pico`），或树莓派自身的 GPIO、I2C 和 SPI（`--board gpiochip`）：真实引脚。
* **`--trace`** 显示每一次 I2C 和 SPI 传输，无论真实还是虚拟。
* **串行端口**作为 `busio.UART`，**电脑的网络**作为 `socketpool`、`wifi` 和 `ssl`，**低功耗蓝牙**配虚拟控制器或作为真实控制器的 Pico W（低功耗蓝牙）。
* **在 VS Code 中调试：** 断点、单步、变量（调试）。

## 相关链接

- [github仓库](https://github.com/MakerClassCZ/cp-desktop-lab)
