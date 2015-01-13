##### Table of Contents
* [TODO](#todo)
* [Esp8266 Flashing](#espflashing)  
* [Headers](#headers)

<a name="todo"/>
# TODO
* Make an auto setup toolchain and example programs from wiki
* Weekly Reports
* Sample UART rx/tx ESP8266 driver

<a name="espflashing"/>
# ESP8266 Flashing and config

Set up the ESP8266 toolchain with instructions and help from [their wiki](https://github.com/esp8266/esp8266-wiki/wiki/Toolchain)



# AT Flashing Notes
Default communication parameters are 115200bps, 8N1 for older version and 9600bps, 8N1 for 0.9.2.2 ctrl-j for lf

sudo esptool.py write_flash 0x00000 boot_v1.1.bin 0x01000 user1.bin 0x7E000 blank.bin