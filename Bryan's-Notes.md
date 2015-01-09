# 1/9/15

## Webserver

### Zoomcharts

Today the ticket was resolved. Turns out I had downloaded an older version of Zoomcharts somehow when converting to a free license. I was able to download the newest version from their website. After testing it out, it seems to work even better than before.

---

# 1/8/15

## ESP8266

I installed the toolchain for the ESP8266 this morning by following the [Toolchain Wiki Tutorial](https://github.com/esp8266/esp8266-wiki/wiki/Toolchain). After I did this, Henry pushed a script to the repository that essentially does the whole process automatically. My manual process seems to work the same, minus one change. We need to get the esptool program into the bin directory of the user so it can be executed from wherever:

    sudo ln -s /opt/Espressif/esptool-py/esptool.py /usr/local/bin

Henry found a [forum post](http://www.esp8266.com/viewtopic.php?f=6&t=376) today that looks to be a complex version of a web server that we could adapt to use with our application. It seems to become an access point if no network configuration is set, and a web server otherwise.

A couple changes had to be made in order to get the cloned repository to work properly:

1. [Heatshrink](https://github.com/atomicobject/heatshrink) had to be cloned to this `/opt/Esressif/source-code-examples/esphttpd/lib/heatshrink/`
2. It seems as though the Makefile was using the syntax of an esptool that is deprecated. A few modifications had to be made to this file:

Header changes:

    ...
    #Esptool.py path and port
    ESPTOOL     ?= esptool.py
    ...

Changes to flash routine:

    ...
    flash: $(FW_FILE_1) $(FW_FILE_2)
	    -$(ESPTOOL) --port $(ESPPORT) write_flash 0x00000 firmware/0x00000.bin 0x40000 firmware/0x40000.bin
    ...

Changes to htmlflash routine:

    ...
    htmlflash: webpages.espfs
	    if [ $$(stat -c '%s' webpages.espfs) -gt $$(( 0x2E000 )) ]; then echo "webpages.espfs too big!"; false; fi
	    $(ESPTOOL) --port $(ESPPORT) write_flash 0x12000 webpages.espfs
    ...

With these changes made, I can now follow the instructions in the tutorial to get the ESP8266 to run the web server code, which is the next step in the process.

I got the web server code to _seemingly_ work, I'll have to explore it more tomorrow. Here is the process to get the esphttpd code uploaded and configured:

    sudo make flash
    # reset ESP8266
    sudo make htmlflash
    # disconnect GPIO0 (floating)

After doing the above, a new wireless network should form, "ESPxxxx"

Connect to this network and go to [http://192.168.4.1](http://192.168.4.1) to play around with the web server.

---

# 1/7/15

## Webserver

### Zoomcharts

Today I got the [Zoomcharts](zoomcharts.com) license converted from trial to free, which brought up issues with how the chart now looks. I think it's a bug, so I've filed a [ticket](https://zoomcharts.freshdesk.com/support/tickets/107) with their system. Chart development is halted until this resolves. If it doesn't resolve in a reasonable amount of time, I'll have to decide on a new charting library.

## ESP8266

I followed the instructions on [This Page](http://www.xess.com/blog/esp8266-is-alive/) to get the ESP connected to a serial-usb adapter.
![Image](http://www.xess.com/static/media/uploads/blog/devbisme/2014-10-09/V080_V090.png)

I dove into the [Forum](esp8266.com) to start looking at ways to get this thing to do what we want. I'll look into using the "official" GCC compiler in the image provided by [this post](http://www.esp8266.com/viewtopic.php?f=9&t=430) and see where that leads. The virtual machine is up and running, need to install 32 bit eclipse.

(1/8/15)- lubuntu credentials (since I keep forgetting):
* username: esp8266
* password: espressif