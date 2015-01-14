##### Table of Contents
* [TODO](#todo)
* [ESP8266](#esp8266)  
  * [ESP8266 Flashing](#espflashing)  
*

<a name="todo"/>
# TODO
* Make an auto setup toolchain and example programs from wiki
* Weekly Reports
* Sample UART rx/tx ESP8266 driver

<a name="espflashing"/>
# ESP8266 Flashing and Config

Set up the ESP8266 toolchain with instructions and help from [their wiki](https://github.com/esp8266/esp8266-wiki/wiki/Toolchain)

# 1/13/14
## AT Flashing Notes
Correctly compiled and flashed the AT demo, continuing UART demo communication.  
Default communication parameters are 115200bps, 8N1 for older version and 9600bps, 8N1 for 0.9.2.2 ctrl-j for lf

sudo esptool.py write_flash 0x00000 boot_v1.1.bin 0x01000 user1.bin 0x7E000 blank.bin

# Week of 1/5/14
# ESP8266 SDK Progress: 
* Set up firmware to configure an internet connection if there is none.
* Forked the esp-httpd project webserver into our repo
* Goals:
  * With internet connection, be able to send some garbage data to the server via UART
  * Server hardcoded for now, that isn't configured
  * Doesn't establish a connection, just sends garbage, and receives the http response
  * What this entails: UART send/receive drivers, TCP send/receive drivers
  * Starter code began with esp webserver http://git.spritesserver.nl/esphttpd.git/, and AT example