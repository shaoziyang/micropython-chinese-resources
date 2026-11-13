# 可穿戴电子手套 MITTEN V2

**可穿戴电子手套，将手势翻译为语音音频。**

一旦配置并同步完成，MITTEN 可以在不依赖 PC、浏览器、前端或后端的情况下，识别手势并播放关联的音频。

Web 应用程序通过 Web Serial API，使用 MITTEN V2 串行协议直接与 ESP32 通信。

- 5 个柔性传感器用于测量手指弯曲
- MPU6050 用于手部方向和运动
- ESP32 搭载 MicroPython 作为固件
- DFPlayer Mini 用于从 microSD 卡自主播放 MP3
- Web 应用程序（React + Vite + TypeScript）
- 后端 API（Node.js + Express + TypeScript + SQLite），同时负责准备/生成音频

## 仓库结构

```
mitten/
├── .github/              # CI 和自动化更新
├── apps/
│   ├── web/              # React + Vite + TypeScript
│   └── api/              # Node.js + Express + TypeScript + SQLite
├── firmware/
│   └── esp32/            # MicroPython
├── packages/
│   └── contracts/        # 共享类型、协议和验证的实现
├── tools/
│   └── esp32-simulator/  # ESP32 模拟器（stdin/stdout NDJSON）
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   ├── protocol.md
│   ├── gesture-format.md
│   ├── synchronization.md
│   ├── development.md
│   ├── legacy/           # MITTEN V1 的历史文档
│   └── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
├── AGENTS.md
└── README.md
```

## 演示状态

MITTEN V2.1 可以在没有实体手套的情况下通过软件进行演示：

- 公共首页解释了目标、范围、硬件、软件和手势流程。
- 应用程序允许注册、认证、手势库、采集和同步。
- 综合测试套件涵盖了注册、模拟采集、持久化、同步、重启、识别以及发往 DFPlayer 的 UART 帧。

官方模拟器使用 stdin/stdout 的 NDJSON。它不直接连接到 Web 界面，也不替代 Web Serial。首页的概念演示同样不测量真实精度。


## 文档

请参阅 `docs/README.md` 了解文档层次结构。主要文档：

- `docs/protocol.md`：V2 串行协议。
- `docs/gesture-format.md`：手势数据的规范格式。
- `docs/synchronization.md`：事务性同步和原子持久化。
- `docs/requirements.md`：功能需求和验收标准。
- `docs/architecture.md`：系统总体架构。
- `docs/software-validation.md`：无硬件验证的范围和证据。
- `docs/google-authentication.md`：Google Identity Services 的配置和限制。
- `docs/development.md`：准备、本地运行和贡献验证。

贡献说明见 `CONTRIBUTING.md`，安全报告见 `SECURITY.md`。

## 链接

- [github仓库](https://github.com/erosciceri-ai/mitten-v2)
