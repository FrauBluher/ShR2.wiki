Boards to consider:
* Beaglebone Black
* Raspberry Pi 2
* ODROID 2
* Edison

Not looking at:
* FPGAs such as MachXO3L due to their complexity and power consumption concerns
* CI20 due to its size
* Gizmo 2 due to cost and power consumption
* Hummingboard due to lack of documentation

High level pro and cons of each:

## Beaglebone Black $45
Pros:
* Familiar, already using one
* Already own
* Comes with eMMC

Cons:
* Weakest CPU
* Somewhat poor support

## Raspberry Pi 2 @ $35
Pros:
* 900MHz quad core A7 CPU
* Open GPU
* Best documentation and community support

Cons:
* May be difficult to obtain
* Highest claimed typical power consumption (0.6A@5V)


## ODROID C1 @ $35
Pros:
* 1.5 GHz quad core A5 CPU (probably 40% faster per core than raspi)
* Lower claimed power consumption (hard to believe)
* On board RTC
*eMMC port

Cons:
* Possibly higher power consumption (0.5A@5V claimed)
* Concerns with documentation, GPIO pins, and ability to use GPU for FFT

## Intel Edison $50
Pros:
* Built in WiFi and Bluetooth
* Lowest power consumption (< 1W)
* Smallest size

Cons:
* Extra complexity
* 1.8V logic
* Lack of proper USB ports
