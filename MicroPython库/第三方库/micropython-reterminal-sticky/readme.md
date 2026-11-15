# 适用于 reTerminal Sticky 的 MicroPython

适用于 Seeed reTerminal Sticky 的 MicroPython 固件和库，这是一款搭载 3.97 英寸 800×480 电子纸面板的 ESP32-S3R8 设备。

## 状态

可在配备 SSD1677 显示驱动的设备上运行：板级定义、支持局部刷新和四级灰度的面板驱动、电池电量计与关机功能，以及可兼作 REPL 的 BLE UART（Nordic UART Service）。尚未支持：替代的 SSD2677 驱动、触摸、其他传感器驱动、深度睡眠。

## 开始

```bash
git clone https://github.com/carlosperate/micropython-reterminal-sticky.git
cd micropython-reterminal-sticky
pip install --group dev     # pip 25.1 或更高版本
```

`python make.py submodules` 会获取 MicroPython，并且只获取 esp32 和 unix 端口所需的内部子模块。递归初始化子模块会获取所有端口的子模块。

## 构建

`make.py` 只需要 Python 和 Docker。构建在 Espressif 的 `espressif/idf:v5.5.2` Docker 镜像中运行，输出到 `build/`。它是为 Linux、macOS 和 Windows 编写的，但未在 Windows 上测试。

```bash
python make.py firmware  # build/SEEED_RETERMINAL_STICKY/firmware.bin
python make.py unix      # build/unix/micropython，x86-64 用于 viper（在 Apple 芯片上模拟）
```

烧录在主机上运行，因为从 Docker 访问 USB 设备并不简单。

> **请先备份原厂固件**，因为擦除会移除设备自身的数据（其 Seeedash 身份、设置和 Wi-Fi 凭据），只有备份才能恢复它们。
>
> **首次烧录前请先擦除**，否则 MicroPython 会在其文件系统所在位置找到原厂数据，并将其报告为损坏。

```bash
# 备份大约需要 20 分钟，更高的波特率在 macOS 上会失败（参见故障排查）
esptool --chip esp32s3 --port PORT --baud 230400 read-flash 0 ALL sticky-backup.bin
esptool --chip esp32s3 --port PORT verify-flash 0 sticky-backup.bin
esptool --chip esp32s3 --port PORT erase-flash
esptool --chip esp32s3 --port PORT --baud 921600 write-flash 0 build/SEEED_RETERMINAL_STICKY/firmware.bin
# 要恢复原厂固件
esptool --chip esp32s3 --port PORT --baud 921600 write-flash 0 sticky-backup.bin
```

## 链接

- [github 仓库](https://github.com/carlosperate/micropython-reterminal-sticky)
