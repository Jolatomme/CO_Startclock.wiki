Equity in sport is really a key point during the competition. In Orienteering
competition, equity is not guaranteed. Start time is different for every
category and for every racer in the category. The race start for a competitor
is managed through a start clock, which has no synchronization with the race
finish clock, managed by a punching system. As we all know, two clocks which
are not synchronized will deviate from each other and will introduce
uncertainty on the effective race time. The proposed project is trying to
correct this problem by keeping the start clock to the absolute time delivered
by the DCF77 signal.

## DCF77

DCF77 is a German longwave time signal and standard-frequency radio station. It
is controlled by the Physikalisch-Technische Bundesanstalt (PTB), Germany's
national physics laboratory and transmits in continuous operation (24 hours).
The highly accurate 77.5 kHz (3868.2897806 m wavelength) carrier signal is
generated from local atomic clocks that are linked with the German master
clocks at the PTB in Braunschweig. The DCF77 time signal is used for the
dissemination of the German national legal time to the public. More here on
[Wikipedia](https://en.wikipedia.org/wiki/DCF77).


Receivers are quite common, low cost and easy to operate. Some libraries ready
to use are available on the web.

## Clock realization

DCF77 signal reception is not always guaranteed as signal quality may be
affected by various factors. To guarantee the best operation, it is mandatory
to synchronize the micro-controller Real Time Clock (RTC) with the DCF77 signal.
When successful reception is achieved, micro-controller RTC is synchronized.If DCF frame
reception fails, the time is still managed by the RTC. Doing this way, RTC clock
deviation is minimal.

### Software platform
<img src="https://github.com/Jolatomme/CO_Startclock/wiki/images/Micropython-logo.svg" width="128">


[Micropython](https://micropython.org) is used for stake of simplicity and rapid prototyping.
The [nucleo_flash](https://github.com/Jolatomme/CO_Startclock/tree/main/nucleo_flash) is the content
to be uploaded in micro-controller flash. This can be done using:
* [ampy](https://pypi.org/project/adafruit-ampy)
* [rshell](https://github.com/dhylands/rshell)

### Micro-controller platform
<img src="https://github.com/Jolatomme/CO_Startclock/wiki/images/STM32-cortex.jpg" width="128">


Popular [STM32](https://www.st.com/en/microcontrollers-microprocessors/stm32-32-bit-arm-cortex-mcus.html) platform is used. Boards are affordable
and easy to use especially the [nucleo platform](https://www.st.com/en/evaluation-tools/stm32-nucleo-boards.html).

As of micropython version 1.22.2, the following Nucleo boards are supported:
* NUCLEO_F091RC
* NUCLEO_F401RE
* NUCLEO_F411RE
* NUCLEO_F412ZG
* NUCLEO_F413ZH
* NUCLEO_F429ZI
* NUCLEO_F439ZI
* NUCLEO_F446RE
* NUCLEO_F722ZE
* NUCLEO_F746ZG
* NUCLEO_F756ZG
* NUCLEO_F767ZI
* NUCLEO_G0B1RE
* NUCLEO_G474RE
* NUCLEO_H563ZI
* NUCLEO_H723ZG
* NUCLEO_H743ZI
* NUCLEO_L073RZ
* NUCLEO_L152RE
* NUCLEO_L432KC
* NUCLEO_L452RE
* NUCLEO_L476RG
* NUCLEO_L4A6ZG
* NUCLEO_WB55
* NUCLEO_WL55

### DCF77 receiver

### DOT Matrix display
