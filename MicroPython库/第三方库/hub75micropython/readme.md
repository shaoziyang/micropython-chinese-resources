# Hub75micropython

使用 ESP32 驱动带有 Hub75 协议的 LED 矩阵。

![](hub75micropython.webp)

**SPI 实现方式**

本库使用软件 SPI 来移入像素数据。它使用了六个独立的 SPI 通道，每种颜色两个通道，上半部分一个、下半部分一个。通常对于 Hub75 面板，六个通道会同时移入数据，并且一次显示两行、每行包含三种颜色。尝试过用 GPIO 位翻转（bitbanging）的方式来实现这种思路，但速度太慢，显示闪烁相当明显。SPI 移入数据的速度要快得多，不过每一行和每个颜色通道是按如下方式逐个点亮的：

    移入第一行的红色数据，关闭输出，锁存数据，开启输出
    移入第一行的绿色数据，关闭输出，锁存数据，开启输出
    移入第一行的蓝色数据，关闭输出，锁存数据，开启输出
    移入第二行的红色数据，关闭输出，锁存数据，开启输出
    移入第二行的绿色数据，关闭输出，锁存数据，开启输出
    移入第二行的蓝色数据，关闭输出，锁存数据，开启输出

    ……

    移入最后一行的红色数据，关闭输出，锁存数据，开启输出
    移入最后一行的绿色数据，关闭输出，锁存数据，开启输出
    移入最后一行的蓝色数据，关闭输出，锁存数据，开启输出

SPI 方式也有缺点，例如画面通常偏暗。可以通过增加每一行的点亮时间来改善，但这会降低帧率，并可能导致闪烁。

![](hackerbox.webp)


## 使用方法
```python
import hub75
import matrixdata
from logo import logo

ROW_SIZE = 32
COL_SIZE = 64

config = hub75.Hub75SpiConfiguration()
matrix = matrixdata.MatrixData(ROW_SIZE, COL_SIZE)
hub75spi = hub75.Hub75Spi(matrix, config)

# Show Python Logo
matrix.set_pixels(0, 16, logo)

while True:
    hub75spi.display_data()
```

## 相关链接

- [github 库](https://github.com/benjohnemmett/Hub75MicroPython)
- [使用说明](https://benjemmett.com/archives/114)
