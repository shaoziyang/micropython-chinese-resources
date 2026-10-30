# micropython 固件 

## 官方固件

MicroPython官方提供了多种开发板的固件，可以下载开发板对应固件后写入开发板运行。官方固件的下载地址是：

https://micropython.org/download

官方固件根据硬件平台、特性、生产厂家、mcu型号等分类，每一个大类下面还分为多个小类，可以快速找到需要的固件。固件按照硬件平台分为stm32、ESP32、ESP8266、rp2、mimxrt、nrf、cc3200等几大类。

- [stm32](stm32固件.md)
- [ESP32](esp32固件.md)
- [ESP8266](esp8266固件.md)
- [rp2](rp2固件.md)
- [其它固件](其它固件.md)
- [正式版、历史版和功能预版固件](正式版、历史版和功能预版固件.md)


## 第三方固件

除了官方固件，还有一些第三方固件，这些固件通常在官方固件的基础上进行了修改和优化，增加了更多的功能和特性。

- [OpenMV](https://openmv.io/)，机器视觉分支
  - [github](https://github.com/openmv/openmv)
  - [星瞳科技中文教程](https://book.openmv.cc)
- [ESP32 LoBo](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo)，最早的 esp32 移植版（早于官方）
- [LiteX (FPGA)](https://github.com/litex-hub/micropython/tree/litex-rebase/ports/litex)
- [K210_LoBo](https://github.com/loboris/MicroPython_K210_LoBo)，早期的 k210 移植版
- [RTL8722](https://www.amebaiot.com/en/amebad-micropython-getting-started/)，很久未更新
  - [源码](https://github.com/Ameba-AIoT/ameba-MicroPython/blob/main/README_CN.md)
- [FRDM-K64F](https://github.com/teddokano/MicroPython_v1.19.1_zephyr-frdm_k64f)，无源码，无更新
- 勘智
  - [K210](https://github.com/sipeed/MaixPy-v1)，矽速移植版
  - [K230](https://www.kendryte.com/zh/resource/images,k230)
- [PSoc6](https://github.com/Infineon/micropython)
- [pycom](https://github.com/pycom/pycom-micropython-sigfox)，LoRa/Sigfox 物联网通信版
  - [文档](https://docs.pycom.io/)
- [Pybricks](https://github.com/pybricks/pybricks-micropython)，用于 LEGO® 集线器编程
  - [在线编程环境](https://code.pybricks.com/)
- [QuecPython](https://python.quectel.com/doc/quecpython/)，移远定制版
  - [文档](https://python.quectel.com/doc/quecpython/API_reference/zh/)
  - [github](https://github.com/quecpython)
- [MicroPython for AmigaOS (m68k)](https://aminet.net/package/dev/lang/micropython)
- [W600](https://www.wemos.cc/en/latest/w600/w600_pico.html)
  - [W60X MicroPython 使用手册 pdf](https://www.winnermicro.com/upload/1/editor/1546606606618.pdf)

## 固件下载

一般情况下，需要先下载 MicroPython 固件到芯片/开发板，然后才能执行各种功能。

- [固件下载](固件下载/readme.md)
