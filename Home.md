Welcome to the CO StartClock Wiki!

One of the major challenges when organizing an orienteering race is to determine the classification of participants. This must be done by category and based on a simple criterion: the time taken to to complete the course. The person who takes the least time in his or her category, by punching all the
controm ppoints in order is ranked first. On the face of it, the concept may seem simple, but in the field it can be very complicated to determine who has won the race. The timing has to be perfect. This means that the various clocks at the start, finish and call are synchronized. Two clocks based on two different quartz crystals vary. This difference can be significant and perceptible over the duration of a race. For example, it may be impossible to discriminate between two competitors who finish within 5 seconds of each other. The synchronization of clocks on a common time base is essential.
However, clocks cannot always communicate with each other (distance, terrain, etc.). So we need to find another signal that will ensure the synchronization. Two solutions are possible:
- GPS (Global Positioning System) signal
- DCF77 signal

While the GPS signal may not be available (white zone), particularly in mountainous areas, the DCF77 signal is available everywhere. Low frequency by nature (77.5 Khz), it reflects off the different layers of the atmosphere, so it can be picked up anywhere.

# DCF77

DCF77 is a German longwave time signal and standard-frequency radio station. It
is controlled by the Physikalisch-Technische Bundesanstalt (PTB), Germany's
national physics laboratory and transmits in continuous operation (24 hours).
The highly accurate 77.5 kHz (3868.2897806 m wavelength) carrier signal is
generated from local atomic clocks that are linked with the German master
clocks at the PTB in Braunschweig. The DCF77 time signal is used for the
dissemination of the German national legal time to the public. More here on
[Wikipedia](https://en.wikipedia.org/wiki/DCF77).


Source : https://www.aurel32.net/elec/dcf77.php

DCF77 time signal reception is the only way in Europe to obtain accurate time, reliably, with a simple, inexpensive receiver.
(Receiving time signals from a GPS satellite is more difficult to implement).
You can receive the time, date and day of the week. Changeover between summer and winter time.

## DCF77 emitter

# Clock realization

DCF77 signal reception is not always guaranteed as signal quality may be
affected by various factors. To guarantee the best operation, it is mandatory
to synchronize the micro-controller Real Time Clock (RTC) with the DCF77 signal.
When successful reception is achieved, micro-controller RTC is synchronized.If DCF frame
reception fails, the time is still managed by the RTC. Doing this way, RTC clock
deviation is minimal.

## Software platform
<img src="https://github.com/Jolatomme/CO_Startclock/wiki/images/Micropython-logo.svg" width="128">


[Micropython](https://micropython.org) is used for stake of simplicity and rapid prototyping.
The [nucleo_flash](https://github.com/Jolatomme/CO_Startclock/tree/main/nucleo_flash) is the content
to be uploaded in micro-controller flash. This can be done using:
* [ampy](https://pypi.org/project/adafruit-ampy)
* [rshell](https://github.com/dhylands/rshell)

## Micro-controller platform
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

## DCF77 receiver

## DOT Matrix display
