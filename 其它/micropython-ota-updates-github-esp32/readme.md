# ESP32 从 github 进行 MicroPython OTA 更新

MicroPython设备不需要每次应用程序更改时都回到桌面上。我的 [MicroPython OTA 更新器分叉](https://github.com/smysnk/micropython-ota-updater) 允许 ESP32 在启动时检查已配置的 GitHub 分支，将分支 HEAD 与设备上已安装的提交 SHA 进行比较，并在这些值不同时启动新的 Python 应用程序。

这是一个应用程序文件更新程序。它替换了设备托管 src 目录中的 Python 文件；它不会通过无线方式重写 MicroPython 固件映像。固件安装仍然是一个单独的、由主机驱动的操作。


## 快速开始

从边界和启动时间路径开始：设备上发生了什么变化，什么保持不变，以及修订版是否可以运行。

更新程序遵循有保护的切换：GitHub 识别目标，ESP32 将其放置在正在运行的应用程序旁边，确认决定新副本是否保留。

![](micropython-ota-short-version.svg)

![](micropython-ota-updater-startup.svg)

概念图显示了 MicroPython OTA 更新程序选择分支或发布提交，将其放置在当前应用程序旁边，并确认或回滚新应用程序。

如果下载或暂存失败，当前应用程序将保持原位。如果设备在新应用程序确认成功启动之前复位，则下一次启动将恢复 `src.pearlier`。

分叉核心意义：GitHub提供部署状态，提交SHA标识，确认握手决定何时可以安全删除之前的应用程序。


### 应用程序 OTA 不是固件 OTA

设备上有两个独立的层：
- MicroPython 固件提供解释器、板级支持、文件系统、网络、TLS和运行时API。
- 应用程序文件是由该解释器执行的 Python 模块、配置和资源。

此项目将更新应用层。它可以替换`src/main.py`和应用程序托管`src`树的其余部分，但它不能远程将设备从一个 MicroPython 固件版本移动到另一个版本。

MicroPython 在官方 [ESP32_GENERIC 下载页面](https://micropython.org/download/ESP32_GENERIC/)上发布固件，并记录了支持ESP32 OTA的分区变体。本地固件OTA需要单独设计的映像验证、分区、引导确认和恢复机制。[ESP32分区API](https://docs.micropython.org/en/latest/library/esp32.html)是该问题的相关起点。

将术语分开使承诺更有用：此更新程序缩短了正常的应用程序开发循环，而不声称是远程固件管理系统。


## 起源和部署模型

与原始项目相比，分叉更有意义：发布成为分支，语义版本成为提交SHA。

### 项目从何而来

Ronald de Huysscher 描述了 [MicroPython 中的原始方法 —— OTA更新和GitHub，天作之合](https://medium.com/@ronald.dehuysser/micropython-ota-updates-and-github-a-match-made-in-heaven-45fde670d4eb)。附带的 [rdehuyss/micropython ota更新库](https://github.com/rdehuyss/micropython-ota-updater)使用GitHub版本和语义版本作为部署检查点。

当每次更新都应该是有意发布时，这种设计才有意义。设备可以请求最新版本，比较版本，并仅在发布新版本时安装。

我的分叉开始时也有同样的实际压力 —— 小型设备安装后更新起来很不方便 —— 但更改了部署协议。我想要设备来追踪一个分支，分叉不在源代码旁边维护发布版本，而是将配置分支上的最新提交 SHA 视为版本。

随着 MicroPython 和部署工具的改变，当前的分叉已经远离了2018年的实现。版本3是一个有意打破的简化：存储库引导源代码现在位于`device/`下，而远程管理的应用程序仍然是设备的`src`树。它针对 MicroPython 1.28.0 上的`ESP32_GENERIC`配置文件，使用 mpremote 进行主机部署，在写入之前验证下载固定固件，向 GitHub 执行经过验证的 HTTPS 请求，使用可用空间检查进行更新，并要求新安装的应用程序确认关键启动成功。

版本3还缩小了应用程序的边界。引导程序不再向应用程序代码中注入自定义请求、日志或时间包装器；应用程序只接收设备设置和更新程序，然后导入所需的标准MicroPython模块。

![](changed.webp)


## 快速开始

将更新程序安装在一个 `ESP32_GENERIC` 电路板上，并从 GitHub 启动一个最小的应用程序。

### 1. 创建应用程序存储库

对于这个例子，使用预配置的 [micropython ota quickstart 存储库](https://github.com/smysnk/micropython-ota-quickstart)。使用[此模板创建自己的公共存储库](https://github.com/smysnk/micropython-ota-quickstart/generate)；它已经包含了所需的`src/main.py`和`start(settings，updater)`入口点。

### 2. 安装主机工具

```bash
git clone https://github.com/smysnk/micropython-ota-updater.git
cd micropython-ota-updater

python3 -m venv .venv
. .venv/bin/activate
make install
```

### 3. 配置设备

```bash
cp device/env.example.py device/env.local.py
```

先在 `deponte/env.local.py` 中设置 Wi-Fi 凭据和应用程序仓库

```bash
'wifiAP': 'YOUR_WIFI_NAME',
'wifiPassword': 'YOUR_WIFI_PASSWORD',
'githubRemote': 'https://github.com/YOUR_NAME/YOUR_APPLICATION',
```

然后选择一种更新模式。

**跟踪一个分支**: 从所选分支安装当前提交。这是开发时的默认选项,也是最简单的选项。

```bash
'githubUpdateMode': 'branch',
'githubRemoteBranch': 'main',
```

**跟踪 GitHub 版本**: 安装由最新发布的非草稿、非预发布版本标记的提交。

```bash
'githubUpdateMode': 'release',
```

发布模式忽略 `githubRemoteBranch`。它将发布标签解析为不可变提交的 SHA,并从该提交中安装 `src`；附加的发布资源不会被下载。

### 4. 写入和部署

通过 USB 连接ESP32，确认 `mpremote` 可以查看:

```bash
python -m mpremote devs
```

警告: `erase` 删除现有固件及设备上的所有文件。

连接一个兼容的电路板，自动端口检测通常就足够了:

```bash
make erase flash deploy
make repl
```

REPL 将显示：

```
ota-controller: OTA application started
ota-controller: heartbeat 1
ota-controller: heartbeat 2
```

### 5. 发布更新

在模板创建的应用程序仓库中编辑 `src/main.py`，提交并推送到 GitHub。按下电路板的复位按钮，或在 REPL 中输入 Ctrl-D。更新器将安装提交的新分支，并保留之前的应用程序，直到新版本调用 `updaterr.confirm()`。

以下部分更详细地介绍了程序协议和恢复。


## 更新生命周期和恢复

安全模型是一个序列，而不是一个单一的替换步骤：单独暂存文件，保留设备本地配置，仅在验证后进行交换，并还原未确认的应用程序。

### 分阶段更新的工作原理

安装的应用程序在 `src/.version` 中记录其源代码版本。在启动时，更新程序向 GitHub 的 committes API 询问配置分支上的最新提交，并将返回的 SHA 与该文件进行比较。

当SHA匹配时，更新程序会保留应用程序树。当它们不同时，它会执行分阶段更新：
1. 在执行新工作之前，恢复中断或未确认的早期更新。
2. 检查文件系统是否至少具有配置的最小可用空间。
3. 递归地将远程存储库的 `src` 目录下载到 `src.next` 中。
4. 将远程提交 SHA 写入 `src.next/.version` 并读回。
5. 创建一个 `.ota-pending` 待处理标记。
6. 将当前 `src` 目录重命名为 `src.previous`。
7. 重命名 `src.next` 为 `src`。
8. 导入并启动新安装的应用程序。

当 `.ota-pending` 存在时更新程序保留 `src.previous`，应用程序拥有最终决定权：

```python
import machine
import time


def start(settings, updater):
    # A reset before confirmation restores src.previous on the next boot.
    watchdog = machine.WDT(timeout=60000) if settings.get('watchdog') else None
    
    # Confirm only after critical initialization has succeeded.
    updater.confirm()
    
    while True:
        if watchdog:
            watchdog.feed()
        time.sleep(1)
```

版本3调用 `start(settings, updater)`。HTTP、日志、时间和监视器策略是应用程序关注的问题，而不是引导注入的包装器。

调用 `updater.confirm()` 会删除挂起的标记和之前的应用程序。如果新模块无法导入，其启动会引发异常，或者设备在确认之前复位，则恢复会还原之前的文件树。

确认应该在足够的初始化之后发生，以知道新应用程序是可用的。但在进入无限主循环之前，调用它会立即丧失大部分回滚保护；从不调用它会使以后的每次重新启动看起来都像是失败的更新。

### 将设备配置保留在更新之外

Wi-Fi凭据和存储库令牌不应位于被替换的应用程序树中。版本3将引导源代码保存在存储库的 `device/` 目录下，并将所选的本地配置复制到 ESP32 上的 `/env.py`。远程管理的应用程序仍然位于设备上的 `/src` 下。

从跟踪的架构创建忽略的本地配置：

```bash
cp device/env.example.py device/env.local.py
```

最小分支跟踪配置如下：

```
settings = {
    'wifiAP': 'YOUR_WIFI_NAME',
    'wifiPassword': 'YOUR_WIFI_PASSWORD',
    'controllerName': 'ota-controller',
    'wifiConnectTimeout': 30,
    'debug': False,
    'httpTimeout': 10,
    'githubRemote': 'https://github.com/OWNER/APPLICATION_REPOSITORY',
    'githubUpdateMode': 'branch',
    'githubRemoteBranch': 'main',
    'githubToken': '',
    'otaMinimumFreeBytes': 65536,
    }
```

要遵循GitHub release，请将 `GitHubUpdateMode` 设置为 `release`。发布模式安装由最新发布的非草稿、非预发布版本标记的提交，并忽略 `githubRemoteBranch`。

将 `device/env.local.py` 置于版本控制之外，可以防止普通部署路径发布设备凭据或用另一个设备的配置覆盖一个设备。它仍然是存储在设备上的敏感数据，因此物理访问和文件系统访问仍然是威胁模型的一部分。

### 更新失败时会发生什么？

不同的故障点会产生不同的结果：

- 在转移过程中，Wi-Fi、DNS、GitHub、TLS或下载错误会使当前的 `src` 树保持不变。
- 可用空间不足会在目录交换之前停止更新。
- 分阶段版本读回失败会停止交换。
- 交换过程中出现异常，试图还原 `src.previous`。
- 在写入挂起标记后但在确认之前进行复位，会导致下一次更新程序运行还原上一个应用程序。
- 当上一个应用程序可用时，导入或启动异常会调用回滚和复位。

恢复模型刻意保守：未经确认的应用程序被视为失败。这降低了保留无法完成关键启动的应用程序的风险，但它并未使整个系统在数据库意义上进行交易。闪存磨损、文件系统损坏、引导文件损坏、GitHub可用性丢失和物理设备故障仍然超出了目录交换协议可以解决的范围。


## 安装和GitHub集成

运行更新程序取决于连接的两端：设备上支持的 MicroPython 和 ESP32 引导程序，以及精心绑定的 GitHub 集成。

### 在ESP32上安装更新程序

该更新程序适用于最近具有网络功能的 MicroPython 构建，具有经过验证的HTTPS、可写目录和重命名操作，以及足够的存储空间用于活动应用程序、暂存树和回滚副本。MicroPython 1.23 和之后版本应该兼容，但目前验证的基线仍然是`ESP32_GENERIC` 以及MicroPython 1.28.0，固定在`manifest.json`中。其它硬件和版本应保持未验证状态，直到在硬件上测试通过 TLS、文件系统、内存和复位行为。

对于第一次部署，[`micropython ota quickstart` 模板](https://github.com/smysnk/micropython-ota-quickstart)提供了所需的 `src/main.py` 和 `start(settings, updater)` 入口点。从该模板创建一个应用程序存储库，将 `githubRemote` 指向它，并将应用程序更改提交到配置的分支。

开发和主机端验证在虚拟环境中开始：

```bash
python3 -m venv .venv
. .venv/bin/activate
make install-dev
make test-python
make test-mpy
```

根 `manifest.json` 固定电路板工件、芯片、闪存地址、波特率和 SHA-256 校验和。下载和闪烁仍然是显式的主机上操作：

```bash
# Destructive: erases firmware and every file on the selected device.
make erase

# Downloads the pinned artifact, verifies SHA-256, and flashes it.
make flash

# Copies device/ plus device/env.local.py, then soft-resets.
make deploy

make repl
make smoke-test
```

第一次的擦除和写入不是 OTA 操作。它们建立了以后应用程序文件更新所依赖的解释器和引导文件。

### GitHub身份验证、速率限制和TLS

公共存储库可以在没有令牌的情况下读取。GitHub 目前记录的主要 REST API 限制为未经身份验证的客户端每小时 60 次请求，而大多数已通过身份验证的用户每小时 5000 次请求。因为更新程序检索目录列表和单个文件，所以大型递归源代码树每次更新可能会消耗多个请求。请参阅 [GitHub 的 REST API 速率限制文档](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) 以及 [Repository Contents API](https://docs.github.com/en/rest/repos/contents)。

对于私有存储库，使用对应用程序存储库具有只读访问权限的细粒度令牌。当前分叉将其作为Bearer令牌发送。不要在设备中嵌入具有广泛特权的个人令牌。

传输也是更新边界的一部分。该分叉包括 `api.github.com` 和 `raw.githubusercontent.com` 的 CA 根，启用证书和主机名验证，并拒绝无法识别的HTTPS主机。这些根和GitHub的实时证书链是发布维护输入，而不是永久常量。因此，存储库将其实时TLS测试与确定性单元测试分开：

```
make test-live-tls
```

TLS保护传输，GitHub的提交SHA标识所请求的存储库状态。这与独立签名的应用程序清单不同。需要单独签名机构的部署需要额外的签名和密钥管理设计。


## 制约因素和替代方案

设计是有意专注的。它的操作限制和相邻的更新器方法阐明了这个分支和SHA工作流适合什么，不适合什么。

### 操作边界

此更新程序通过接受几个边界而保持相对较小：

- 当跟踪的SHA发生变化时，它会下载完整的托管 `src` 树；它不是一个更改的文件同步协议。
- 文件系统需要为当前和暂存的应用程序以及配置的保留空间留出空间。
- GitHub既是源主机，也是部署状态API。
- 移动被跟踪的分支可以部署或回滚应用程序状态，因此分支权限很重要。
- 支持的配置文件比“可以运行MicroPython的电路板”窄
- 捆绑的信任根、GitHub API版本、MicroPython兼容性和固定固件工件需要进行发布审查。
- 固件更换仍然需要主机或单独的固件OTA设计。

这些限制值得说明，因为“OTA”可以暗示一个完整的设备管理平台。该项目是一个针对已知ESP32和存储库工作流的集中应用程序交付机制。

### 与其他MicroPython更新方法的比较

根据控制部署的内容选择机制：

- [最初的rdehuyss更新程序](https://github.com/rdehuyss/micropython-ota-updater)适合GitHub发布和语义版本工作流。
- 此分叉适用于GitHub分支，并通过分阶段确认和回滚提交SHA工作流。
- [PyPI 上的 micropython-ota](https://pypi.org/project/micropython-ota/) 由 HTTP 托管的版本文件和应用程序文件，这在 GitHub 不作为面向设备服务时非常有用。
- [ugit](https://github.com/turfptax/ugit) 提供了一个更广泛的面向 Git 的同步工作流，具有增量更新、忽略规则、备份和恢复功能。
- 固件分区更新程序解决了替换解释器或固件映像的不同问题。

当源存储库已经表示部署工作流并且更新机制应该保持可读时，基于分支的分叉是有吸引力的。对于大型车队、间歇性连接的产品、已签署的发布环境或需要独立推出队列和遥测的设备来说，这并不是自动的最佳选择。


## 常见问题

### 它能更新MicroPython固件吗？

不能。`make flash`工作流从连接的主机下载、验证和写入固件。OTA更新仅替换托管应用程序树。

### 它可以从私有GitHub存储库更新吗？

当前代码支持承载令牌身份验证。对一个存储库使用仅限于只读访问的细粒度令牌，并将设备文件系统视为敏感的。

### 为什么使用提交SHA而不是版本号？

SHA已经在被跟踪的分支HEAD处确定了确切的存储库状态。这消除了单独的版本维护步骤，但也使部署分支的每一个可接受的更改在操作上都有意义。

### 如果设备在更新过程中断电怎么办？

在重命名当前树之前，文件会被暂存。挂起标记和上一个目录使下一次启动能够识别未确认的交换并还原上一个应用程序。该存储库包括中断点的故障注入测试，但硬件和文件系统故障永远无法完全消除。

### 它支持ESP8266吗？

没有经过验证。此仓库当前使用 MicroPython 1.28.0 验证 `ESP32_GENERIC`。除非成功测试了 ESP8266 的当前固件、TLS、存储、文件系统、内存、复位行为和物理硬件路径，否则应将其描述为未验证。

### 它多久检查一次更新？

引导更新程序在引导时进行检查。应用程序可以选择何时再次调用比较助手，但重复检查需要考虑网络可用性、GitHub速率限制以及用于输入更新路径的复位行为。


## 更小的部署循环

2018年的原始更新程序表明，GitHub 可以作为 MicroPython 应用程序更新的实用来源。这个分叉保留了这个想法，并改变了发布方式：分支即是通道，提交SHA是版本，`src.next` 是暂存区，`updater.confirm()` 是新应用程序变得足够可信的地方。

这并不能将ESP32变成一个完整的车队管理平台。它确实使一个常见的嵌入式工作流程不那么尴尬：更新经过测试的Python应用程序代码，而无需检索设备并为每次更改刷新其固件。

源代码、设置说明、支持矩阵、恢复说明和验证命令位于 [smysnk/micropython-ota-updater](https://github.com/smysnk/micropython-ota-updater) 中。相关的 [icroPython OTA-Updater 项目页面](https://smysnk.com/project/micropython-ota-updater)使分支与网站的其他部分保持连接。
