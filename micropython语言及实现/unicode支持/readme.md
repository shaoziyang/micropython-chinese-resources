# Unicode 支持

MicroPython为字符串提供Unicode支持。默认情况下，所有第1层、第2层和第3层硬件都启用了Unicode支持，但可以使用不同的构建配置进行更改。

## 术语

本文档使用以下Unicode术语：
- **代码点**：在U+0000到U+10FFFF范围内的单个Unicode值，例如U+0041 `A` 或U+1F600 `😀`。MicroPython字符串是代码点序列。
- **字符**：非正式地用于表示代码点。请注意，用户感知的字符（字形）可能由几个代码点组成，例如一个基本字母后面是组合标记。
- **字节**：单个8位值。在UTF-8中，每个码位存储为一到四个字节（见下文）。

`len()`、索引和切片等操作作用于代码点，而不是字素或显示宽度，因此一个基础字母后跟一个组合标记算作两个代码点。


## 字符编码

MicroPython对所有字符串使用UTF-8编码。

启用Unicode支持时（MICROPY_PY_BUILTINS_STR_Unicode），字符串可以包含从U+0000到U+10FFFF的任何有效Unicode码点。
ASCII字符（0-127）存储在一个字节中，使其与没有Unicode支持的系统一样具有内存效率。多字节UTF-8码位根据码位使用2-4个字节：
- U+0000到U+007F:1字节（ASCII）
- U+0080至U+07FF:2个字节
- U+0800到U+FFFF:3字节
- U+10000到U+10FFFF:4字节


## 编码和解码

`bytes.decode()`  和 `str.encode()` 方法支持以下编码：
- UTF-8（'UTF-8'或'utf8'）
- ASCII（“scii”）

其他编码（如'latin-1'、'utf-16'等）不受支持，并将引发 `LookupError`。编码参数还必须与支持的字符串之一完全匹配（例如，“utf8”有效，但“UTF8”无效）。

例如：
```python
>>> '中文'.encode('utf-8')
b'\xe4\xb8\xad\xe6\x96\x87'
>>> b'\xe4\xb8\xad\xe6\x96\x87'.decode('utf-8')
'中文'
```

### 错误处理

当解码包含无效UTF-8序列的字节时，`bytes.decode()` 的 `errors` 参数控制行为：
- 'strict'（默认）：引发 `UnicodeError`
- 'ignore'：跳过无效字节（需要 `MICROPY_PY_BUILTINS_BYTS_DECODE_ERRORS`）
- 'replace'：用U+FFFD `�` 替换无效字节 （需要 `MICROPY_PY_BUILTINS_BYTS_DECODE_ERRORS`）

例如：
```python
>>> # Strict mode (default) raises an error
>>> b'hello\xffworld'.decode('utf-8')
UnicodeError: invalid UTF-8
>>> # Ignore mode skips invalid bytes
>>> b'hello\xffworld'.decode('utf-8', 'ignore')
'helloworld'
>>> # Replace mode substitutes replacement character
>>> b'hello\xffworld'.decode('utf-8', 'replace')
'hello�world'
```

对于内存敏感的应用程序，在处理不可信或部分损坏的数据时，考虑使用 'ignore' 模式，因为它避免了引发异常，同时仍能恢复有效文本。

同样的错误处理适用于解码任何像对象这样的字节，包括通过 `str()` 构造函数（例如 `str(buf，'utf-8'，'replace')`，其中 buf 是字节、字节数组、内存视图或数组对象）。

### 编码到字节

函数 `str.encode()` 和 `bytes()` 构造函数接受一个编码参数，该参数可以是 'utf8'、'utf-8' 或 'ascii'：
```python
>>>“abc”编码（“ascii”）
b'abc'
```

如果指定了编码 'ascii'，则如果字符串包含非ascii字符，则会引发异常。

在这些从字符串到字节的转换中不支持 'ignore' 和 'replace' 错误值，并且忽略任何错误参数。


## 字符串方法

启用 Unicode 支持时，字符串方法对代码点而不是字节进行操作：
- str.center() - 统计宽度计算的代码点
- len(s) - 返回码点数（不是字节数）
- 代码点边界上的字符串索引和切片工作
- 不支持显示宽度计算（东亚宽度、组合字符等）

示例：
```python
>>> s = 'Hello'
>>> len(s)
5
>>> s = 'Hello 你好'
>>> len(s)
8
>>> len(s.encode())
12
>>> s.center(12)
'  Hello 你好  '
```


## 字符串格式化

`%c` 格式说明符和 `{:c}` 格式代码支持完整的 Unicode：
- 接受 0 到 0x10FFFF 的代码点
- 正确编码多字节 UTF-8 代码点
- 代码点无效引发 `ValueError`

示例：
```python
>>> '%c' % 65             # ASCII
'A'
>>> '%c' % 0x03B1         # Greek α
'α'
>>> '%c' % 0x1F600        # Emoji 😀
'😀'
>>> '{:c}'.format(0x4E2D) # Chinese 中
'中'
>>> # Invalid code point
>>> '%c' % 0x110000
ValueError: %c arg not in range(0x110000)
```

F字符串也支持 `:c` 格式代码：
```python
>>> code_point = 0x2665 # Heart suit ♥
>>> f'I {code_point:c} Python'
'I ♥ Python'
```


## 构建配置

Unicode 功能由 `mpconfigport.h` 中的几个构建时标志位控制：

- MICROPY_PY_BUILTINS_STR_UNICODE

  启用Unicode字符串支持。启用后，字符串可以包含任何有效的Unicode字符，字符串操作在字符边界而不是字节边界上工作。
  
  默认值：在 `MICROPY_CONFIG_ROM_LEVEL_BASIC_FEATURES` 及以上版本中启用。

  在所有第1、2和3层硬件上启用。

- MICROPY_PY_BUILTINS_STR_UNICODE_CHECK

  在字符串操作期间启用UTF-8验证。禁用时，字符串操作可能会产生不正确的结果，其中UTF-8序列无效。

  默认值：遵循 `MICROPY_PY_BUILTINS_STR_UNICODE` 设置。

  在所有第1、2和3层硬件上启用。

- MICROPY_PY_BUILTINS_BYTES_DECODE_ERRORS

  为 `bytes.decode()` 启用 'ignore' 和 'replace' 错误处理程序。启用后，可以跳过无效的UTF-8字节（'ignore'）或用U+FFFD替换（'replace'）。
  
  默认值：在 `MICROPY_CONFIG_ROM_LEVEL_EXTRA_FEATURES` 及以上版本中启用。

  在 alif、esp32、esp8266、mimxrt、renesas ra、rp2、samd（仅限SAMD51）、stm32、unix 和 webassembly 上启用。

### 配置示例

对于闪存有限的受限硬件，禁用错误处理程序：
```c
#define MICROPY_PY_BUILTINS_BYTES_DECODE_ERRORS (0)
```

对于具有更多资源的硬件，启用所有Unicode功能：
```c
#define MICROPY_CONFIG_ROM_LEVEL (MICROPY_CONFIG_ROM_LEVEL_EXTRA_FEATURES)
// This automatically enables:
// - MICROPY_PY_BUILTINS_STR_UNICODE
// - MICROPY_PY_BUILTINS_BYTES_DECODE_ERRORS
```


## 局限性

与 CPython 相比，MicroPython 对 Unicode 支持有一些局限性：
- 仅支持UTF-8和ASCII编码
- 不支持Unicode规范化
- 没有支持区域设置的字符串操作
- errors参数只接受位置参数（不接受关键字参数）
- `upper()`、`lower()`等字符串方法仅对ASCII有效
- MicroPython 交互式 REPL 和 `input()` 函数目前对 Unicode 的支持有限。行编辑器不知道字符的显示宽度：宽字符（例如许多CJK字符）占据两个终端列，而字形簇（基本代码点加组合标记，或表情符号序列）可以跨越多个代码点，但占据一列。因为编辑会跟踪代码点而不是显示的列，所以退格键和左/右箭头等行编辑键可能会使光标与屏幕上显示的文本不对齐。一种解决方法是将Unicode文本放置在UTF-8编码的MicroPython脚本中，并使用 `mpremote run <script.py>` 运行它。
