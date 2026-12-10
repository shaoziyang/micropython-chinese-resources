# MicroPython DLN-2 桥接

让一块 MicroPython 开发板伪装成 **Diolan DLN-2 USB 适配器**，从而让 Linux 主线驱动（`dln2`、`i2c-dln2`、`spi-dln2`、`gpio-dln2`、`dln2-adc`，自 Linux 4.0 起均已内置）绑定到它。插上开发板后，主机上就会出现 `/dev/i2c-N`、一个 SPI 控制器、一个 `/dev/gpiochipN` 和一个 IIO ADC，**主机端无需安装任何软件**。

基于 `machine.USBDevice` 和 micropython-lib 的 `usb-device` 的纯 Python 实现。它仅使用可移植的 `machine.I2C`、`SPI`、`Pin`、`ADC` 和 `Timer` 方法，因此应能在任何支持运行时 USB 的设备上运行（rp2、samd、esp32-S2/S3）。协议遵循 Linux 驱动和 Noralf Trønnes 的 [pico-usb-io-board](https://github.com/notro/pico-usb-io-board)（C，CC0）。

> **状态：原型。** 已在 Pico 2（RP2350，MicroPython v1.29.0）上针对 Linux 6.18（WSL2，从匹配源码构建的 DLN-2 模块）测试：I2C 适配器配合 `i2cdetect`、gpiochip 输出、输入和 `gpiomon` 边沿、IIO 原始读取以及 20 Hz 触发缓冲均正常工作。SPI 通过原始 USB 重放 `spi-dln2` 的请求进行测试（因为该内核没有 SPI 核心）。实测往返约 1.5 ms；SPI 约 100 KiB/s。

## 安装

```bash
mpremote mip install usb-device usb-device-cdc
mpremote cp dln2.py :
mpremote cp examples/pico2_main.py :main.py
```

`usb-device-cdc` 是可选的。仅当你想要示例中的 REPL 时才安装它。

## 用法

```python
from machine import I2C, Pin
import dln2

bridge = dln2.DLN2(i2c=I2C(0, sda=Pin(4), scl=Pin(5)), gpio=[Pin(2), Pin(3)])
dln2.init(bridge)                       # 或 dln2.init(bridge, cdc_interface)
```

| 参数 | Linux 端 |
|---|---|
| `i2c` | 已配置的 `machine.I2C`。成为 `dln2-i2c` 适配器。 |
| `spi`, `spi_cs` | 已配置的 `machine.SPI` 加上 1–8 个片选 `Pin`（低电平有效）。模式和频率由 Linux 通过 `spi.init()` 设置。仅支持 8 位帧。 |
| `spi_min_hz`, `spi_max_hz` | 报告给 Linux 的频率范围。超出范围的请求会被钳制。 |
| `gpio` | 最多 32 个 `Pin` 或 `(Pin, pull)` 元组。列表索引 = gpiochip 线路。每当 Linux 改变方向时重新应用上拉。 |
| `adc` | 最多 8 个 `machine.ADC`。使用 `read_u16()` 读取并报告为 10 位，由驱动修正。 |
| `timer` | 可选的 `machine.Timer`，用于周期性 ADC 事件（IIO 触发缓冲）。 |

省略的外设会回复错误，因此只有该 Linux 子驱动无法探测，其余仍会绑定。

`dln2.init()` 启用 USB 并将桥接作为 **接口 0**，因为 Linux 驱动只绑定接口 0。因此它会禁用内置 USB REPL。要保留 REPL，请传入一个 `usb.device.cdc.CDCInterface` 并用 `os.dupterm()` 重定向它，如 `examples/pico2_main.py` 所做。软复位会恢复正常 USB 设备，直到 `main.py` 再次运行。

所有工作都在 USB 传输回调中完成，因此 `init()` 立即返回，REPL 保持可用。`bridge.last_error` 保存最后一个意外处理器异常，`bridge.events_dropped` 计数在背压下丢弃的 GPIO/ADC 事件。

## Linux 端

```bash
sudo modprobe i2c-dev
i2cdetect -l                 # dln2-i2c-...
i2cdetect -r -y N            # 驱动没有 SMBus Quick，所以使用 -r
gpiodetect                   # dln2 芯片；gpioset/gpioget/gpiomon 均可工作
cat /sys/bus/iio/devices/iio:deviceN/in_voltage0_raw
```

SPI 控制器出现在 `/sys/class/spi_master/` 中。`/dev/spidev*` 节点仅在其上声明了 SPI 设备后才出现，例如通过 DT 覆盖层或一个小内核模块。

桥接使用 Diolan 的 VID:PID（`a257:2013`），以便原厂驱动匹配它。这对原型开发没问题。对于任何你分发的东西，请使用你自己的 ID（`dln2.init(bridge, id_vendor=..., id_product=...)`）并通过 `echo VID PID > /sys/bus/usb/drivers/dln2/new_id` 绑定它们。

## 限制

- 每个请求都在 Python 中处理。预期延迟为毫秒级而非微秒级。这对传感器和 GPIO 没问题，但不适合突发式 SPI。
- 仅全速 USB：端点使用 64 字节数据包。
- 不支持 GPIO 去抖。电平事件通过边沿以模拟，如果引脚已处于该电平则立即执行。
- 释放 GPIO 线路会将其恢复为输入。USB 复位也会停止事件并将输出恢复为输入。
- 各只有一个 I2C、SPI 和 ADC 端口：这是 Linux 驱动的限制。

## 测试

```bash
python -m unittest discover -s tests
# 或在 MicroPython unix 端口上，将 micropython-lib 的 unittest 放到 MICROPYPATH：
MICROPYPATH=.:tests:<micropython-lib>/python-stdlib/unittest micropython tests/test_dln2.py
```

## 许可证

MIT；版权所有 2026 Matt Trentini。参见 `LICENSE`。



## 相关链接

- [github仓库](https://github.com/mattytrentini/micropython-dln2)
