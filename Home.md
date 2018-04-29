# Quick reference for the Raspberry Pi Zero / W
![](https://openclipart.org/download/280972/gpiopinsv3withpi.svg)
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

ld= Pin(47, Pin.OUT)    # create output pin on GPIO47 (on-board LED)
ld.value(0)             # set pin to off/low
ld.value(1)             # set pin to on/high

p0 = Pin(17, Pin.IN)    # create input pin on GPIO17 (board pin #11)
print(p0.value())       # get value, 0 or 1

p2 = Pin(27, Pin.IN, Pin.PULL_UP) # enable internal pull-up resistor
p3 = Pin(22, Pin.OUT, value=1) # set pin high on creation
```
