# 仿生六足机器人 HexaPud

一个开源、18 自由度的仿生六足机器人，由运行 MicroPython 的 ESP32 微控制器驱动。具备解析式 3 自由度几何逆运动学、8 方向全向矢量行走、双模式变形（6 足 ↔ 4 足螳螂爬行），以及自托管的 Wi-Fi Web 驾驶舱。


## 核心特性

- **解析式 3 自由度几何逆运动学**：使用 `atan2` 和余弦定理的闭式三角求解器，在 ESP32 上执行时间低于 1 毫秒。
- **8 方向全向运动**：2D 坐标旋转矩阵将全局驾驶方向矢量变换为 6 条径向安装腿各自的局部坐标系。
- **双模式变形**：
  - **6 足六足模式**：交替三角步态，同步支撑推动和抛物线空中摆动。
  - **4 足四足模式**：将中间腿折叠成抬高的螳螂姿态，同时外侧腿执行宽大的对角爬行。
- **扩展运动范围**：安全关节运动包络（基节：50°–130°，股节：30°–150°，胫节：30°–150°），支持 65 mm 长步幅和 46 mm 离地间隙。
- **非阻塞 50Hz 实时事件循环**：使用 `select.poll(0)` 进行套接字轮询，实现即时紧急停止，无 FreeRTOS 调度器延迟。
- **独立 Wi-Fi Web 驾驶舱**：自托管接入点（`HexaPud-Bot`，`192.168.4.1`），提供响应式控制界面，带 8 向自锁虚拟摇杆、底盘升降调节（±65 mm）和实时速度配置。


## 电路原理图

![](hexapud.webp)

## 引脚分配与接线

| 接口 | ESP32 引脚 | 目标设备 | 备注 |
|---|---|---|---|
| **I2C SDA** | `GPIO 21` | PCA9685 #1 & #2 `SDA` | 快速模式（400kHz） |
| **I2C SCL** | `GPIO 23` | PCA9685 #1 & #2 `SCL` | 快速模式（400kHz） |
| **I2C 地址 #1** | — | `0x40`（默认） | 左腿：0（左前），1（左中），2（左后） |
| **I2C 地址 #2** | — | `0x41`（桥接 A0） | 右腿：3（右后），4（右中），5（右前） |


## 仓库结构

```
HexaPud/
├── cad/                            # 3D 可打印底盘（.3mf）和腿部（.stl）模型
│   ├── body/                       # 主底盘板和垫片
│   └── legs/                       # 右腿、左腿（镜像）和通用腿部件
├── firmware/                       # 生产用 ESP32 MicroPython 固件
│   ├── main.py                     # 主控制器和 Wi-Fi Web 服务器
│   ├── pca9685.py                  # I2C 16 通道 12 位 PWM 驱动器
│   └── index.html                  # 独立 Web 驾驶舱界面
├── tests/                          # 诊断和校准实用程序
│   ├── single_leg_arduino/         # C++ 单腿串口测试草图
│   ├── single_leg_micropython/     # MicroPython 单腿测试脚本
│   └── hexapod_cli_test/           # 无头 18 舵机 REPL 校准 CLI
├── tools/                          # 校准和刷写实用程序
│   ├── calibrate_servo.py          # 交互式单关节偏移计算器
│   ├── drivers/                    # CH341 USB 转 UART 驱动
│   └── firmware_bin/               # ESP32 MicroPython 二进制镜像
├── docs/                           # 技术文档和设计资源
│   ├── assets/                     # 高分辨率图表、流程图和 GIF
│   ├── media/                      # 演示视频、照片和行走 GIF
│   ├── calibration_offsets.md      # 硬件偏移表和关节映射
│   └── presentation_deck.md        # 技术演示幻灯片
├── .gitignore
├── LICENSE
└── README.md
```


## 相关链接

- [github仓库](https://github.com/Krishnanshu06/hexapud)

