# MPyFlow：在 VS Code 中无缝开发 MicroPython

为 MicroPython 开发提供开箱即用的完整工作流——从文件管理、代码补全到执行和 REPL，全程无需手动配置。


## 核心功能

| 特性 | 说明 |
|---|---|
| **开箱即用** | 即使电脑上没有安装 Python，MPyFlow 也会自动创建独立的 `.venv`、安装 `mpremote`，并通过 `uv` 自动下载独立的 Python 3.12 |
| **无原生串口绑定问题** | 使用 MicroPython 官方 `mpremote` 传输层，不依赖可能在 VS Code 更新后失效的 C++/Electron 原生插件 |
| **零串口冲突** | 文件浏览、上传、脚本执行和交互式 REPL 共享同一个持久串口连接 |
| **开发板感知的自动补全** | 连接 ESP32、树莓派 Pico 或 STM32 后，自动安装对应的 MicroPython 类型存根，并配置 Pylance/Pyright |
| **轻松运行与切换** | 一键运行脚本（▶）、立即停止无限循环（■）、直接切换到另一个脚本（⏭），无需先手动中断 |


## 主要功能

### 统一的项目与开发板浏览器

所有内容集中在一个干净的侧边栏中：

- **Project → On Board**：浏览微控制器上的文件和文件夹。点击任意文件直接打开（`mpremote:///...`），按 `Ctrl+S` 保存回闪存。
- **Project → Repository**：管理本地工作区文件（支持单根和多根工作区），提供新建文件、新建文件夹、重命名和删除。
- **双向拖拽**：将单个文件、多选或整个文件夹从 Repository（或 VS Code 资源管理器）拖到 On Board 以上传——或从 On Board 拖回 Repository 以下载。
- **项目同步（`.mpyignore`）**：仅同步工作区与开发板之间已更改的文件，跳过忽略的路径。

### 交互式 MicroPython 终端

- **实时流式输出**：`print()` 输出实时显示——即使是 `while True:` 无限循环（没有任意的 10 秒超时）。
- **交互式 `input()` 支持**：当脚本等待用户输入时，直接在终端中键入。
- **智能的每文件控制**：
  - 绿色 ▶ —— 在开发板上运行文件。
  - 红色 ■（带绿色 ● 运行高亮）—— 停止活动脚本（`Ctrl+C`）。
  - 琥珀色 ⏭ —— 停止当前运行的脚本并立即启动另一个文件。
- **即时 REPL 访问**：随时点击 **Open REPL (>_)** 停止任何运行中的任务并直接进入 `>>>`。

### 内置 mip 包管理器与开发板控制

- **通过 USB 安装库**：点击 On Board 上的包图标（或运行 `MicroPython: Install Package (mip)`）从 micropython-lib 或 GitHub（例如 `umqtt.simple`、`ssd1306`、`github:user/repo/package.json`）直接安装到 `/lib`——开发板无需 Wi-Fi。
- **软复位（`Ctrl+D`）与硬复位（`machine.reset()`）**：直接从侧边栏标题栏操作。


## 支持的开发板

MPyFlow 适用于 `mpremote` 支持的任何微控制器，并在连接时自动安装匹配的 IntelliSense 存根：

| 开发板 / 硬件 | 自动检测的存根 |
|---|---|
| ESP32 / ESP32-S2 / ESP32-S3 / ESP32-C3 / ESP32-C6 | `micropython-esp32-stubs` |
| ESP8266 | `micropython-esp8266-stubs` |
| Raspberry Pi Pico / RP2040 / RP2350 | `micropython-rp2-stubs` |
| STM32 / Pyboard | `micropython-stm32-stubs` |
| SAMD21 / SAMD51 | `micropython-samd-stubs` |
| Unix / 其他 MicroPython | `micropython-unix-stubs` / `micropython-stdlib-stubs` |



