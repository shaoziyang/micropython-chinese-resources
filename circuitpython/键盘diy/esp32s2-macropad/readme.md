# esp32s2-macropad

一款桌面宏键盘，配备 **12 个机械按键** 和一块 **0.96 英寸 OLED**，它既是状态面板，也是一个小巧的“伴侣”：显示当前激活层、最后按下的按键、12 键映射图（按下时高亮），以及一张在你打字时会眨眼 / 开心、在你离开时会睡觉的脸。

它可在 **ESP32-S2 Mini、LOLIN S3 Mini 和 ESP32-S3 Super Mini** 上运行——通过 `firmware/kb.py` 中的一行代码选择开发板。一切都通过 ESP32 自带的 USB HID 实现——电脑上**无需驱动、无需额外软件**，开发板上也**无需额外库**（只需 CircuitPython + KMK）。

![](layout.png)

| **开发板** | ESP32-S2 Mini · LOLIN S3 Mini · ESP32-S3 Super Mini |
|---|---|
| **按键** | 12 × 开关——**MX** 或 **6×6 轻触**，二选一 |
| **屏幕** | 0.96" OLED SSD1306 128×64，I2C |
| **层** | 2（媒体 + 导航） |
| **固件** | CircuitPython + KMK + 自行编写的 OLED 驱动 |
| **外壳尺寸** | MX：91 × 98 × 19 mm · 轻触：**75 × 86 × 11 mm** |
| **连接** | USB-C（数据线） |

### 支持的开发板

| 开发板 | 芯片 | CircuitPython（开发板 ID） | I2C | BLE | 备注 |
|---|---|---|---|---|---|
| **ESP32-S2 Mini** | ESP32-S2FN4R2 | `lolin_s2_mini` | SDA `IO33`，SCL `IO35` | ✗ | 默认，最成熟 |
| **LOLIN S3 Mini** | ESP32-S3FH4R2 | `lolin_s3_mini` | SDA `IO35`，SCL `IO36` | ✓ | 27 个 IO，尺寸与 S2 Mini 相同 |
| **ESP32-S3 Super Mini** | ESP32-S3FH4R2 | `generic_esp32s3_supermini` | SDA `IO33`，SCL `IO34` | ✓ | 23.5 × 18 mm，35 个 GPIO |

选择开发板的方式（在 `firmware/kb.py` 中）：

```python
BOARD = "s2"            # "s2" | "s3_mini" | "s3_supermini"
```

或者不编辑文件——在 `CIRCUITPY` 中创建 `settings.toml`：

```toml
MACROPAD_BOARD = "s3_mini"
```

> **关于 S3 的说明：** 两款 S3 开发板都有 **蓝牙 LE**，所以理论上可以做成无线的。那需要 `adafruit_ble` 库（Adafruit bundle）和 KMK 中的 `HIDModes.BLE`——本仓库尚未启用，因为会增加依赖。默认版本仍然是 USB。
>
> **关于 S3 Super Mini 的说明：** 这块开发板的 CircuitPython 目前仅在 **11.0.0-alpha** 频道提供（尚无稳定版）。如果需要稳定版，请使用 S2 或 S3 Mini。

---

## 仓库内容

| 文件 | 内容 |
|---|---|
| `firmware/kb.py` | 选择开发板 + 引脚映射 → 按键和 OLED 的 I2C 引脚 |
| `firmware/profiles.py` | 三块开发板的引脚表（也被图像生成器使用） |
| `firmware/code.py` | 键位映射、层、屏幕标签、OLED 初始化 |
| `firmware/ui.py` | 屏幕内容：顶栏、伴侣脸、按键映射、日志 |
| `firmware/ssd1306.py` | OLED 驱动（I2C、帧缓冲、文本）——无外部库 |
| `firmware/font5x7.py` | 5×7 位图字体（由 `tools/gen_font.py` 生成） |
| `firmware/bringup.py` | 硬件测试：按键、I2C、OLED 和打字测试 |
| `hardware/wiring_s2.png` | ESP32-S2 Mini 接线图 |
| `hardware/wiring_s3_mini.png` | LOLIN S3 Mini 接线图 |
| `hardware/wiring_s3_supermini.png` | ESP32-S3 Super Mini 接线图 |
| `hardware/wiring.md` | 三块开发板的引脚表 + OLED 备注 |
| `hardware/oled_states.png` | 4 种状态下的屏幕显示 |
| `hardware/layout.png` | 俯视图 |
| `hardware/plate_mx_1to1.pdf` | MX 版 **1:1** 比例定位板模板 |
| `hardware/plate_tactile_1to1.pdf` | 轻触版 **1:1** 比例定位板模板 |
| `hardware/case_mx.scad` | MX 版 3D 外壳（14 mm 孔，高 19 mm） |
| `hardware/case_tactile.scad` | 轻触版 3D 外壳（7 mm 孔，高 11 mm） |
| `hardware/render_mx.png` | MX 外壳 3D 渲染图 |
| `hardware/render_tactile.png` | 轻触外壳 3D 渲染图 |
| `hardware/bom.csv` | 物料清单 |
| `tools/deploy.ps1` | 一键复制固件 + KMK 到开发板 |
| `tools/push_to_github.ps1` | 一键创建 GitHub 仓库 + 推送 |
| `tools/make_diagrams.py` | 重新生成所有图片 |
| `tools/render_case.ps1` | 导出 STL（OpenSCAD）+ 渲染外壳为 PNG |
| `tools/render_case.py` | z-buffer 渲染器（无 OpenGL） |
| `tools/gen_font.py` | OLED 位图字体生成器 |


## 两个版本：MX 或轻触

本仓库提供**两个机械版本**。固件、接线和键位映射**完全相同**——区别仅在于打印/切割部件。

| | **MX** | **轻触 6×6** |
|---|---|---|
| 开关 | MX 红/棕/蓝（14 mm） | 6×6 mm 轻触 |
| 按键间距 | 19.05 mm | 15 mm |
| 外壳尺寸 | 91 × 98 × 19 mm | **75 × 86 × 11 mm** |
| 定位板孔 | 14 × 14 mm | 7 mm 圆形 |
| 12 个开关价格 | 70–120 千印尼盾 | **15–25 千印尼盾** |
| 键帽 | 必须 1u | 不必须（可选圆形帽） |
| 打字手感 | 长行程，弹簧 | 短促咔哒，干脆 |
| 外壳 | `hardware/case_mx.scad` | `hardware/case_tactile.scad` |
| 1:1 模板 | `hardware/plate_mx_1to1.pdf` | `hardware/plate_tactile_1to1.pdf` |

**选择 MX 如果**你想要真正键盘的手感、有键帽、且不在意成本/外壳高度。

**选择轻触如果**你想要便宜、薄（11 mm）、快速搭建、不需要键帽。这也是第一次尝试的最佳选择。

### 如果选择轻触：3 个重要事项

1. **不要使用同侧的两个引脚。** 同侧的引脚在内部已连通——如果两个都焊上，按钮会永久短路。使用一个左脚 + 一个右脚（1-3、1-4、2-3 或 2-4）。用万用表检查：**不**按下时导通的组合是错误的。
2. **不要用母排针。** 轻触外壳内部高度仅约 6 mm。直接将线焊到开发板焊盘上（或使用低矮排针）。MX 版有 14 mm 空间，可以使用排针。
3. **使用 6×6×9.5 轻触**（长执行器），让按钮从定位板突出约 2 mm。6×6×5 的会太凹陷。

> 两个外壳都**尚未经过打印测试**。先打印定位板，试装 1 个开关，然后再打印托盘。


## 键位映射

```
层 0（默认）                           层 1（按住 K12）
┌────────┬────────┬────────┬────────┐  ┌────────┬────────┬────────┬────────┐
│  MUTE  │  VOL-  │  VOL+  │  PLAY  │  │   ·    │  HOME  │   ↑    │  END   │
├────────┼────────┼────────┼────────┤  ├────────┼────────┼────────┼────────┤
│  PREV  │  NEXT  │  BRI-  │  BRI+  │  │   ·    │   ←    │   ↓    │   →    │
├────────┼────────┼────────┼────────┤  ├────────┼────────┼────────┼────────┤
│ Ctrl+C │ Ctrl+V │ Ctrl+Z │  NAV   │  │ PGUP   │ PGDN   │  DEL   │   ·    │
└────────┴────────┴────────┴────────┘  └────────┴────────┴────────┴────────┘
```

`·` = 穿透到下层（`KC.TRNS`），所以按键仍正常工作。层 1 中的 K12 保留为 `·`，因为按住期间它的位置已被 `KC.MO(1)` 使用。

---

## 屏幕：显示内容

| 部分 | 内容 |
|---|---|
| 顶栏（白色） | `L0 MEDIA` / `L1 NAV` + 开发板上电后的时间 |
| `LAST` 行 | 最后按下的按键 |
| 左侧 | 伴侣脸（见下表） |
| 右侧 | 心情（`SIAP` / `ASYIK` / `TIDUR`）、空闲时间、按键次数 |
| 左下 | 4×3 按键映射；填充框 = 按键被按下 |
| 右下 | 最后 3 个按键 |

伴侣脸：

| 条件 | 脸 |
|---|---|
| 刚上电 / 空闲 | 中性，每约 4 秒眨眼 |
| 按键后 0.9 秒内 | 开心（眼睛 `^ ^`，脸颊） |
| 超过 60 秒未触碰 | 睡觉（闭眼，小嘴） |

屏幕尺寸和内容在 `firmware/ui.py`。通常想改的：

```python
IDLE_HAPPY_MS = 900       # 按键后开心脸持续多久
IDLE_SLEEP_MS = 60000     # 之后伴侣入睡
MOOD_WORDS = ('SIAP', 'ASYIK', 'TIDUR')
```

显示的按键标签**不会**自动从键位映射获取——它们在 `LABELS`（`firmware/code.py`）中。如果你更改键位映射，也要改标签，以免屏幕说谎。可用字符只有 **A–Z、0–9 和少量符号**（`font5x7.py` 中的 5×7 字体）；小写字母会显示为 `?`。

屏幕亮度可在 `code.py` → `SSD1306(i2c, addr, contrast=0xCF)` 中调整（值 0x00–0xFF）。

---

## 自定义

一切都在 `firmware/code.py` 中，每次更改保存后立即生效（开发板自动重启）。完整键码参考：https://github.com/KMKfw/kmk_firmware/blob/main/docs/en/keycodes.md

**更换一个按键**——只需在 `keyboard.keymap` 中改一行：

```python
KC.LCTRL(KC.S),        # 从 Ctrl+C 改为 Ctrl+S
```

**其他已可用的多媒体键**：`KC.MNXT`、`KC.MPRV`、`KC.MPLY`、`KC.MSTP`、`KC.MUTE`、`KC.VOLU`、`KC.VOLD`、`KC.BRIU`、`KC.BRID`、`KC.EJCT`。

**添加层 2（例如数字键盘）：** 在 `keyboard.keymap` 中再加一个列表，在 `LABELS` 中添加对应行，并将 `KC.MO(1)` 改为 `KC.MO(2)`。

**“一键变两键”**（如 `Ctrl+Shift+T`）：

```python
KC.LCTRL(KC.LSFT(KC.T))
```

**更改按键数量：** 删除 `KEY_PINS`、每个层键位映射和 `LABELS` 中的条目——三者必须保持相同长度。

---

## 故障排查

| 症状 | 原因 / 解决方案 |
|---|---|
| 没有 `CIRCUITPY` 驱动器 | 仅充电线，或 TinyUF2 太旧 → 见第 1 步 |
| 开发板不断重启，REPL 显示错误 | `code.py` 中有拼写错误；在 REPL 中阅读错误消息 |
| 所有按键无响应 | `kmk` 不在 `CIRCUITPY` 根目录，或 `code.py` 未复制 |
| **更换开发板后**所有按键无响应 | `kb.py` 中的 `BOARD` 仍是 `"s2"` 而开发板是 S3（或反之）。REPL 会提示引脚不存在 |
| 一个按键无法读取 | 线断 / 引脚错误。用 `bringup.py` 检查 |
| 按键能读但名称错误 | 在 `firmware/profiles.py` 的 `keys` 中交换顺序 |
| K12 无响应，其余正常（S2 Mini） | 旧版丝印：在 `profiles.py` 中将 `'IO12'` → `'IO13'`（开发板 `s2`） |
| S3 Mini 屏幕黑 | S3 Mini 的 I2C 在 `IO35`/`IO36`，不是 S2 的 `IO33`/`IO35` |
| 所有按键反转（始终“按下”） | 开关引脚连接到 3V3 而非 GND。移到 GND |
| **屏幕黑，按键仍工作** | `code.py` 打印 `OLED tidak terdeteksi` → 检查 SDA/SCL 是否接反、VCC 是否获得 3V3、地址是否为 0x3C |
| 屏幕亮但内容颠倒/偏移 | 模块使用 SH1106 驱动（1.3"），不是 SSD1306。更换模块或调整驱动 |
| 屏幕文字变 `?` | 小写字母 / 超出 5×7 字体的字符。使用大写字母 |
| 屏幕闪烁或卡死 | I2C 线太长 / 无上拉。缩短线缆（< 20 cm） |
| 亮度键无效 | Windows 上正常；更改键码 |
| 使用后 USB 端口不识别 | 按 RESET；如有必要进入 bootloader 并重新刷写 |

---

## 后续想法

* 每个按键的 **RGB LED**（WS2812）——需要 1 个数据引脚和 `kmk/extensions/rgb.py`。
* **组合键**（combos）或 **hold-tap**——KMK 中的 `combos` 和 `holdtap` 模块。
* **更大的屏幕**：1.3" 模块（SH1106）或 128×32 OLED——本仓库的驱动只需调整（SH1106 需要 2 像素列偏移）。
* 空闲时的**面部动画**（例如眼睛看向被按下的按键）。
* **其他布局**：4×4、5×3，或添加完整的数字键盘层。

---

## 参考

* CircuitPython：S2 Mini · LOLIN S3 Mini · S3 Super Mini
* KMK 固件：https://github.com/KMKfw/kmk_firmware · 文档：https://github.com/KMKfw/kmk_firmware/tree/main/docs/en
* S2 Mini 引脚图与原理图：https://www.wemos.cc/en/latest/s2/s2_mini.html
* S3 Super Mini 引脚图（35 GPIO）：https://www.espboards.dev/esp32/esp32-s3-super-mini/
* SSD1306 数据手册：https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf
* 基于浏览器的编辑器 + REPL：https://code.circuitpython.org

## 许可证

MIT——见 `LICENSE`。可自由使用、修改和再销售；只需包含版权声明。

## 相关链接

- [github仓库](https://github.com/klemens13/esp32s2-macropad)
