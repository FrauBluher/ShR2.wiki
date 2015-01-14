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
* Default communication parameters are 115200bps, 8N1 for older version and 9600bps, 8N1 for 0.9.2.2 ctrl-j for lf 
## ESP8266 Progress  
* Correctly compiled and flashed the AT demo, continuing UART demo communication.
* Forked the AT demo into our repository
* Left the demo to play around with, and created a copy to modify and start on the uart send/receive, http send/receive drivers

# Week of 1/5/14
## ESP8266 Progress: 
* Built the ESP8266 toolchain, and successfully tested sample programs
* Wrote a script to automatically build the esp8266 [toolchain](https://github.com/esp8266/esp8266-wiki/wiki/Toolchain)
* Forked the esp-httpd project webserver into our repo

## ESP8266 Goals: 
* Set up firmware to configure an internet connection if there is none.
* With internet connection, be able to send some garbage data to the server via UART
* Server hardcoded for now, that isn't configured
* Doesn't establish a connection, just sends garbage, and receives the http response
* What this entails: UART send/receive drivers, TCP send/receive drivers
* Starter code began with esp webserver http://git.spritesserver.nl/esphttpd.git/, and AT example