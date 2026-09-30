# 使用 ROMFS

## 概述

ROMFS（只读存储器文件系统）是一种轻量级的只读文件系统，针对微控制器和嵌入式系统进行了优化，在这些系统中，代码和数据需要存储在闪存中，并在不复制到RAM的情况下高效访问。

ROMFS的主要优点是：
- **零拷贝导入**：存储在ROMFS中的.mpy字节码文件可以直接从闪存（内存映射）执行，而不是先复制到RAM中。这类似于冻结模块的工作方式，但不需要重新刷新整个固件。
- **低RAM开销**：从ROMFS加载的.mpy文件中的字符串和字节常量对象直接从闪存引用，而不是在RAM中复制。
- **灵活部署**：ROMFS映像可以在主机PC上构建，并使用mpremote部署到设备上，而无需重建固件。
- **标准文件系统接口**：ROMFS安装在VFS中，并通过正常的Python文件操作（open、os.listdir、import等）进行访问。
ROMFS是对读写LittleFS/FAT文件系统（位于其他闪存分区中）和冻结模块（编译到固件本身中）的补充。

**注意**：ROMFS需要启用ROMFS支持的固件（`MICROPY_VFS_ROM`）。默认情况下，并非所有硬件或电路板都包含此功能；检查电路板的文档或构建配置。


## 硬件支持

以下硬件支持 ROMFS。在这些硬件上，如果配置了 ROMFS 分区，它将在启动时自动检测到，并安装在 VFS 中的 `/rom` 上。`/rom`和`/rom/lib`都会自动添加到`sys.path`中，以便可以直接导入存储在那里的模块。

| 硬件 | 说明 |
| ---- | ---- |
| alif | 支持配置ROMFS分区。 |
| esp32 | 支持自定义分区表。 |
| esp8266 | 支持存储大于 2MiB 电路板（ESP8266_GENERIC FLASH_2M_ROMFS变体）。 |
| mimxrt | 支持配置ROMFS分区。 |
| nrf | 支持配置ROMFS分区。 |
| qemu | 支持（用于 CLI 测试）。 |
| renesas-ra | 支持配置ROMFS分区。 |
| rp2 | 支持配置ROMFS分区。 |
| samd | 支持配置ROMFS分区。 |
| stm32 | 支持配置ROMFS分区。 |
| unix | 支持（主要用于测试）。 |


## 为硬件或电路板启用ROMFS

目前ROMFS实现是特定于硬件的，需要太多的细节来解释。


## 工作流

使用ROMFS的典型工作流程是：
1. 在PC上创建一个包含要部署的Python文件（或.mpy文件）的目录。
2. 使用 `mpremote romfs deploy<directory>` 构建 romfs 映像并将其部署到设备。
3. ROMFS 将在下次启动时安装在 `/rom` 上（或者如果设备软复位，则可以立即安装）。
4. 设备上的 Python 代码可以像从任何其他文件系统一样从 ROMFS 导入模块。
  例如，在主机PC上，目录 “myapp/” 包含 app.py：
  ```
  $ mpremote romfs deploy myapp/
  ```
  软复位后，设备将可以导入 `/rom/app.mpy` （如果未安装 `mpy_cross`，则为 `/rom/app.py`）。
  或者，可以先在主机PC上构建 ROMFS 映像，然后将其部署到设备上：
  ```
  $ mpremote romfs build myapp
  $ mpremote romfs deploy myapp.romfs
  ```
  请参阅mpremote 命令中 `mpremote romfs commands` 部分。


## 启动时自动挂载

当固件中启用 ROMFS 支持时，MicroPython 将在初始化期间（在`mp_init()`之后）自动尝试在`/ROM`挂载第一个ROM分区。如果分区包含有效的ROMFS映像，则会将其挂载，并且`/rom`和`/rom/lib`都会自动添加到`sys.path`中。
这意味着在通过 mpremote 部署ROMFS映像后，软复位就可以导入新模块。

如果在分区中找不到有效的ROMFS映像（例如在新编程的板上），则会自动跳过挂载。


## 使用mpremote管理 ROMFS

mpremote romfs命令可以查询romfs分区，构建romfs映像，并将映像部署到连接的设备。有关命令语法、选项和示例，请参阅mpremote ROMFS命令。

## ROMFS 使用示例

**部署一个简单的应用程序**

假设一个项目有目录`myapp/`，其结构如下：
```
──myapp
  ├── myapp.py
  ├── utils.py
  └── lib
      └── helper.py
```

部署到设备的 ROMFS
```
$ mpremote romfs deploy myapp/
$ mpremote tree
  tree :
  :/
  └── rom
      ├── lib
      │   └── helper.mpy
      ├── myapp.mpy
      └── utils.mpy
```

在软复位后，这些模块可以从ROMFS导入，其挂载点和lib文件夹已添加到 `sys.path` 中：
```python
import myapp
import utils
import helper
```

**通过 python 列出 ROMFS 内容**

在挂载后，ROMFS 内容可以像任何其他文件系统一样进行浏览：
```python
import os

for entry in os.ilistdir('/rom'):
    print(entry)

# Or simply:
print(os.listdir('/rom'))
```

**手动挂载第二个ROMFS映像**

如果有多个 ROMFS 分区，则可以从设备上的另一个分区挂载第二个ROMFS映像。例如，如果第二个ROMFS分区位于索引2处，则可以使用以下命令挂载它：

```python
import vfs

dev = vfs.rom_ioctl(2, 1) # 获取第二个分区
vfs.mount(vfs.VfsRom(dev), "/rom2")
```

**挂载存储在文件中的ROMFS映像**

以文件形式存储在 ROMFS 中的 ROMFS 镜像可以用嵌套文件系统形式挂载，而无需将其复制到 RAM 中。

例如，如果`/rom/data.romfs`存在，您可以使用以下命令挂载它：
```python
# boot.py
import vfs

with open('/rom/data.romfs', 'rb') as f:
    fs = vfs.VfsRom(f)
    vfs.mount(fs, '/data')
```

在软复位后，嵌套的 ROMFS 可以通过 `/data` 访问：
```python
$ mpremote tree
  tree :
  :/
  ├── boot.py
  ├── data
  │   └── facts.db
  ├── main.py
  └── rom
      ├── data.romfs
      ├── lib
      │   └── helper.mpy
      ├── myapp.mpy
      └── utils.mpy
```
