# ESP32 复古科幻模块

一组不断增加的桌面小型模块，围绕 ESP32 和一块 1.44 英寸 ST7735S 屏幕构建，每个模块都配有一个 3D 打印的复古未来主义外壳。它们共享相同的风格，因此并排放置时，看起来就像同一个复古科幻控制面板。

![](photo_front.webp)

## 模块

| 编号 | 模块 | 状态 | 是什么 |
|---|---|---|---|
| 01 | 控制台 | 已发布在 MakerWorld | 楔形控制台，屏幕位于 60° 面板上。动画屏幕模式，Wi-Fi API |
| 02 | 全息 | 进行中 | 相同的楔形，但更宽。屏幕反射在倾斜的透明薄片上（佩珀尔幻象），因此图像漂浮在外壳内部 |

## 仓库布局

每个模块都有相同的文件夹：

```
NN-module/
├── README.md     它是什么、接线、如何构建
├── firmware/     ESP32 的 MicroPython 代码
├── case/         source/（OpenSCAD）、stl/、Bambu Studio 3MF、参考模型
├── makerworld/   上架包：封面、图片、视频、文档、描述
└── docs/         README 使用的图表和图片
```

## Web 控制面板

通过 Wi-Fi 控制模块的 Next.js 面板位于其自己的仓库中：`esp32-sci-fi-retro-panel`。其 README 介绍了如何刷写板子并将其连接到面板。

## 工具

根目录下的一个 Python 环境服务于所有模块：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install esptool mpremote
```

外壳是参数化 OpenSCAD 模型。使用以下命令导出零件：`openscad --backend=manifold -o part.stl -D 'part="shell"' case/source/<model>.scad`。

机密文件（`wifi_secrets.py`、`.env.local`）、MicroPython `.bin` 以及 `makerworld/originals/` 中的原始手机照片都被 Git 忽略。

|  名称 | 最后提交信息 | 最后提交日期 |
|---|---|---|
| `01-console` | 关闭板子上的 Wi-Fi 省电模式 | 2026年12月1日 |
| `02-holo` | 重组为每个模块一个文件夹，并将面板移出 | 2026年11月26日 |
| `.gitignore` | 添加带像素艺术外星人和人类角色的宠物场景 | 2026年12月1日 |
| `README.md` | 重组为每个模块一个文件夹，并将面板移出 | 2026年11月26日 |

## 相关链接

- [github仓库](https://github.com/lamaro/esp32-sci-fi-retro/)

