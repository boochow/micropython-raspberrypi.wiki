![GPIO pin chart](https://openclipart.org/image/640px/svg_to_png/280972/gpiopinsv3withpi.png)

GPIO pin chart from [openclipart](https://openclipart.org/detail/280972/raspberry-pi-3-gpio-pin-chart-with-pi)
## General board control

The MicroPython REPL is on UART1 (board pin #8=GPIO14=TX, board pin #10=GPIO15=RX) at baudrate 115200, 8 bits, none parity, 1 stop bit.

## Delay and timing
Use the time module:
```
import time

time.sleep(1)           # sleep for 1 second
time.sleep_ms(500)      # sleep for 500 milliseconds
time.sleep_us(10)       # sleep for 10 microseconds
start = time.ticks_ms() # get value of millisecond counter
delta = time.ticks_diff(time.ticks_ms(), start) # compute time difference
```

## Timers

System timers are supported. Use the machine.Timer class with timer ID of 1 or 3:
```
from machine import Timer

tim = Timer(1)
tim.init(period=500000, mode=Timer.ONE_SHOT, callback=lambda t:print(1))
tim.init(period=1000000, mode=Timer.PERIODIC, callback=lambda t:print(2))
tim.deinit()
```
The period is in microseconds.

Timer ID 0 and 2 are used by GPU and not usable.

## Pins and GPIO
Use the machine.Pin class:
```
from machine import Pin

ld = Pin(47, Pin.OUT)   # create output pin on GPIO47 (on-board LED)
ld.value(0)             # set pin to off/low
ld.value(1)             # set pin to on/high

p0 = Pin(17, Pin.IN)    # create input pin on GPIO17 (board pin #11)
print(p0.value())       # get value, 0 or 1

p2 = Pin(27, Pin.IN, Pin.PULL_UP) # enable internal pull-up resistor
p3 = Pin(22, Pin.OUT, value=1) # set pin high on creation
```
Broadcom pin numbering is chosen to control pins not on the on-board connector (the pin connected to on-board LED for example).

## GPU frame buffer

GPU frame buffer is supported. The image is displayed on HDMI port.
Use the gpu module with framebuf module:
```
import gpu, framebuf

gpu.fb_init(640, 480, screen_w=1280, screen_h=720)
fb = framebuf.FrameBuffer(gpu.fb_data(), 640, 480, framebuf.RGB565) # framebuf from GPU
fb.text('MicroPython!', 40, 32, 0xffff)
fb.hline(40, 41, 100, 0xff80)
fb.line(100, 40, 120, 100, 0x7689)
fb.rect(120, 100, 90, 60, 0x3333)
fb.fill_rect(140, 120, 50, 20, 0xfa00)
```
