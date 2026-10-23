# Microbe

![](logo.svg)

一个快速、轻量的 MicroPython IDE：各种开发板、各种连接方式，都在一个小巧的原生应用中。

![](microbe.webp)

Microbe 是一个用于 MicroPython 的桌面 IDE。它直接与开发板通信，提供一个真正了解 `machine`、`rp2` 和 `network` 模块的 Python 语言服务器，并为你烧录固件。它基于 Tauri 而不是 Electron 构建，使用操作系统的 webview 和 Rust 核心，而不是附带一个浏览器。

## 特性

| 特性 | 说明 |
|------|------|
| **各种连接方式** | USB 串口、基于 Wi‑Fi 的 WebREPL、蓝牙低功耗（Nordic UART）、原始 TCP、Telnet（带登录）、RFC 2217 网络串口（远程波特率和复位线），以及一个在 PTY 中运行 MicroPython unix 端口的本地模拟器。 |
| **各种硬件** | rp2、esp32、esp8266、stm32、samd、nrf、mimxrt、renesas‑ra 和 unix 都由小型 TOML 配置文件描述。添加一种硬件只需一个文件，无需改动代码。 |
| **真正的代码智能** | [ty](https://github.com/astral-sh/ty) 作为捆绑的 sidecar 运行。与所连接开发板的端口、类型和固件版本匹配的存根会被下载并合并到一个自定义类型库中，仅 CPython 才有的 API 会被标记为错误。已发布存根不识别的模块（自定义固件、ulab、C 模块）会通过自检开发板生成存根。 |
| **MicroPython 检查** | 一个 tree-sitter 分析引擎会标记仅 CPython 才有的模块及其 MicroPython 替代方案（`threading` → `_thread`/`asyncio`，`RPi.GPIO` → `machine.Pin`）、MicroPython 拒绝的语法（`match`、`except*`），以及所连接开发板没有、无法驱动或连接到 flash 和无线电的引脚。`@rp2.asm_pio`、内联汇编器和 viper 函数内部误报的"未定义名称"错误会被隐藏。 |
| **运行与 REPL** | 运行当前文件，支持流式输出和 `input()`，然后用 ⌘. 停止。它使用 raw‑paste 模式，并以普通 raw REPL 作为回退，每个开发板使用一个 xterm.js 终端。 |
| **文件** | 项目和开发板浏览器，支持内联创建、重命名和删除文件。项目同步仅上传 SHA‑256 发生变化的文件。二进制安全传输，并在可用时使用 WebREPL 的原生文件协议。 |
| **固件** | 检测开发板（运行 MicroPython、UF2 boot 设备、ESP ROM 引导程序，或其 USB id），从 micropython.org 获取正确的构建，并使用 espflash、esptool、UF2 复制或 dfu‑util 进行烧录。当连接运行旧固件的开发板时，它会提供更新。ESP32 开发板会显示其分区表，并可通过任何连接进行空中升级。固件也可以在 Docker 中从源码构建，将你项目的模块和你自己的 C 模块冻结进去。 |
| **包** | 搜索 micropython‑lib 并在主机侧使用 mip 安装，因此即使开发板没有网络也能工作。支持 `github:`/`gitlab:` 网址 和 `.mpy` 构建。 |
| **调试器** | 断点、单步执行（跳过、进入、跳出）、暂停、调用栈、局部变量和全局变量，以及表达式求值，全部在官方固件上运行。文件在主机上进行处理，因此不需要 `sys.settrace`，且 traceback 保留其行号。 |
| **测试** | 带有 `test_*` 函数或 `Test*` / `TestCase` 类（也支持异步）的 `test_*.py` 文件在开发板上运行，并给出每个测试的结果、失败消息和 traceback。 |
| **内存与任务** | 堆块映射及碎片化数据，程序运行时采样的堆使用情况，以及 asyncio 任务的实时视图（休眠、等待、失败）。 |
| **绘图器** | 实时绘制 `print(a, b)` 或 `label:value` 行，旁边显示原始数据流，并支持 CSV 导出。 |
| **同时连接多个开发板** | 每个开发板都有自己的终端、文件树和会话。 |
| **救援与重连** | 侵入失控的 main.py（先复位，然后在启动期间中断，可选禁用 `main.py`），在开发板停止响应时收到通知，并在开发板重新枚举时自动重连。 |
| **面向 AI 代理的 MCP 服务器** | 可选启用。Claude Code 等代理可以通过你看到的相同会话列出开发板、运行代码、读取输出和管理文件。它仅在 127.0.0.1 上提供服务，受 bearer token 保护，并带有只读模式。 |


## 键盘快捷键

| 操作 | 快捷键 |
|------|--------|
| 连接开发板 | ⌘K |
| 运行当前文件 | ⌘↵ / F5 |
| 停止程序 | ⌘. / ⇧F5 |
| 调试当前文件 | F6 |
| 继续 / 跳过 / 进入 / 跳出（调试时） | F8 / F10 / F11 / ⇧F11 |
| 保存 | ⌘S |
| 切换侧边栏 | ⌘B |
| 输入时切换自动补全 | ⌘⇧Space |
| 显示补全 | ⌃Space |
| 在文件树中重命名 / 删除 | F2 / ⌘⌫ |

在 Windows 和 Linux 上，使用 Ctrl 代替 ⌘。


## AI 代理使用 Microbe

打开 设置 → MCP 服务器。Microbe 随后在 `http://127.0.0.1:7357/mcp` 提供模型上下文协议服务。“Copy for Claude Code”会将注册命令放到剪贴板：

```
claude mcp add --transport http microbe http://127.0.0.1:7357/mcp --header "Authorization: Bearer <token>"
```

工具包括 `list_boards`、`board_info`、`exec`、`run_program`、`stop_program`、`read_output`、`list_files`、`read_file`、`write_file`、`make_dir`、`delete_path`、`reset` 和 `check_code`。如果清除“允许运行代码和更改文件”，则只提供只读工具。


## 🔗链接

- [github仓库](https://github.com/mikayelgr/microbe)
