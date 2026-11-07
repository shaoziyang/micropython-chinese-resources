# omnipython-lvgl

omnipython-lvgl是omnipython的一部分，它为CPython、MicroPython兼容和CircuitPython兼容的程序提供了与lv相同的导入lvgl，这些程序来自lvgl头文件生成的一组绑定。

![](hello.png)

```python
import lvgl as lv

lv.init()
disp = lv.display_create(240, 120)
disp.set_color_format(lv.COLOR_FORMAT.RGB565)
buf = bytearray(240 * 120 * 2)
disp.set_buffers(buf, None, len(buf), lv.DISPLAY_RENDER_MODE.FULL)
flushed = []
disp.set_flush_cb(lambda d, area, px: (flushed.append(area.get_width()), d.flush_ready()))

button = lv.button(lv.screen_active())
button.center()
label = lv.label(button)
label.set_text("Hello from LVGL")
button.add_event_cb(lambda e: print("clicked"), lv.EVENT.CLICKED, None)
button.send_event(lv.EVENT.CLICKED, None)

lv.tick_inc(50)
lv.refr_now(disp)
print(label.get_text(), "- drew", flushed[-1], "px wide")
```


- [github](https://github.com/PyDevices/omnipython-lvgl)
- [Docs](https://github.com/PyDevices/omnipython-lvgl/blob/main/docs/index.md)
- [Examples](https://pydevices.github.io/gallery/pyscript/)
- [Roadmap](https://github.com/PyDevices/omnipython-lvgl/blob/main/ROADMAP.md)
