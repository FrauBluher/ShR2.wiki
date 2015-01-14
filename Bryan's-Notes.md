<!-- Begin Table of Contents -->

Table of Contents
* [TODO](#todo)
* [1-14-15](#1-14-15)
  * [ESP8266](#esp8266)
    * [Frontend](#frontend)
    * [Backend](#backend)
* [1-13-15](#1-13-15)
  * [ESP8266](#esp8266)
  * [Webserver](#webserver)
* [1-12-15](#1-12-15)
  * [ESP8266](#esp8266)
  * [Webserver](#webserver)
* [1-9-15](#1-9-15)
  * [Webserver](#webserver)
    * [Zoomcharts](#zoomcharts)
    * [Github's Webhook Service](#github's-webhook-service)
  * [ESP8266](#esp8266)
* [1-8-15](#1-8-15)
  * [ESP8266](#esp8266)
* [1-7-15](#1-7-15)
  * [Webserver](#webserver)
    * [Zoomcharts](#zoomcharts)
  * [ESP8266](#esp8266)
* [Weekly Reports](#weekly-reports)
  * [1-4-15 to 1-10-15](#1-4-15-to-1-10-15)
* [Weekly Meeting Notes](#weekly-meeting-notes)
  * [1-12-15](#1-12-15)

<!-- End Table of Contents -->

# TODO

Catch-all for miscellaneous stuff I'd like to get done

* Prettify homepage (at least get a SEADS logo)
* Make better WiFi icons for esp8266
* Make uwsgi restart automatically after a git pull?
* ESP pages load slowly
* Bootstrap notify for webserver

# 1-14-15

## ESP8266

### Frontend

I measured the speed of a content download from the server this morning, topping out at 40kB/s. This means that any element that is larger than 100kB will take about 3 seconds to load. With this in mind, I began streamlining our libraries for the ESP module, including the bare essentials. Bootstrap and jQuery could stay, but I ended up recompiling them with just the modules I was using.

For the jQuery build, I used [This Website](http://projects.jga.me/jquery-builder/) and built a version with only ajax.

For the Bootstrap build, I used [This Website](http://getbootstrap.com/customize/) to customize the bootstrap. The build consisted of the following items:

![Image](http://i.imgur.com/hpliAgI.png)

This reduced both libraries by about 30%, which saves a total of about 1 second on page load, which is a lot.

In addition to streamlining the libraries, I'm loading them through asynchronous ajax requests. This removes the blocking the download would have if it were included as a standard js plugin:

    <!-- Blocking download -->
    <script src="/static/js/jquery.min.js"></script>

    <!-- Non-blocking download -->
    <script>
        $.getScript("/static/js/jquery.min.js");
    </script>

The downside to this strategy is that the functions contained in the libraries are unavailable until the library is loaded, so the scrolling features and navbar links are non-operational until they download. I thought this was a reasonable tradeoff to get the page to load a little quicker and get some quick content up on the page for the user.

### Backend

On the "backend" of our ESP module, there is a ton of C code that runs which generates the cgi scripts and templates that are served when a page is loaded. One such script, cgiwifi, is the routine that actually queries the device for networks in its area. This is then served back to the webpage in the form of a json that gets interpreted by the javascript on the page.

Since I've moved the functionality of the wifi scan from its own page onto the front page, I needed to move the cgi script to the front page:

    // user_main.c

    HttpdBuiltInUrl builtInUrls[]={
        ...
        {"/index.tpl", cgiEspFsTemplate, tplSetupPage},
        ...
    }

The `builtInUrls` array is a `url->function` map that translates web requests into function calls. The first argument is the url, the second is the template code to be run which returns context for the page, and the third is a cgi script. In this script, the routines carried out in `cgiwifi.c` had to be moved to `cgi.c` where the `tplSetupPage` function now lies.

For future development, tplSetupPage is a great springboard for other functions and pages that require system calls and context.

# 1-13-15

## ESP8266

The FTDI device that is the UART-USB bridge I am using to connect is still operational. I know this because I can connect to it via my machine and read its output. This means the problem lies somewhere in the device handoff for the virtual machine. Which is odd, because for the longest time, the device was able to connect seamlessly. I've reinstalled a fresh lubuntu distribution and am running Henry's toolchain builder on it to see if I can get anything from a fresh install.

What I'd like to do when I can compile to the ESP:
* Fix the signal strength glyph icons to show actual strength
* Slim down the interface to exactly what we want
* Add a custom cgi script to play with the functionality
* Fill in the gaps on the website: add a tutorial

I'd also like to talk with Henry about getting the ESP to start sending data once it's connected to an access point. I would feel much better if we actually had the ESP talking to the web server, since that is the ultimate goal. If we can get a primitive form of that, then everything else will come naturally.

Problem solved! I'm not _exactly_ sure what caused the virtual box to pick up the USB again, but it's working again. After reinstalling the toolchain and testing the make, it just so happened to connect to the FTDI and begin flashing out of the blue. Perhaps it was working all along on the new virtual machine, I had no way of knowing since screen was not installed, which I did not know until I tried to do a read of the USB.

I started playing around with how we can speed up the responsiveness of the webpages served by the ESP. We should be able to use AJAX through jQuery to load new html content on one page. When we do this, it takes out the awkwardness of having to reload scripts and css such as big files like Bootstrap and jQuery when we load a new page. That way, our homepage acts as a "template" and will have a container that changes content based on user interaction:

    <script>
    function wifi() {
        $.ajax({url:"/wifi",success:function(result) {
            $("#container").html(result);
            }})
    }
    </script>

This will load the wifi page we use to scan and connect to a router. In the future, this function can be slimmed down to a `$.load` and it could be triggered by a button's click event.

So the Ajax request goes through and it loads the new content, but for some reason the javascript that should accompany it is not functioning. I will look into this after class.

After more deliberation, I decided to nix the ajax loading for now. The new concept is to have a single page application that takes the user through the set up process. There's a bootstrap theme that I applied on the ESP this evening that simulates pagination through scrolling. If each "page" is looked at like a step in the setup process, then everything would flow nicely.

If this page gets too big and takes a while to load, I may have the page generate piecewise so there is at least something displayed while the rest is being loaded. The sections that haven't come in yet can be filled with loading bars or something.

## Webserver

I took care of some administrative items this morning with the webserver. In the footer, I added logos for UCSC, Baskin, and CITRIS. Two of these were not transparent so I added transparency. I also expanded the size of the graph in preparation for its transformation from bar graph to stacked line graph. Not too exciting.

# 1-12-15

## ESP8266

I was able to add the bootstrap css library to the esp webserver. After playing around with the flash memory, it seems there is somewhere between 300kb and 450kb of memory to work with. This means we shouldn't have any pictures on the esp, since we are already broaching 300kb with Bootstrap and jQuery alone.

Due to the timing of the esp (aka how slow it is), javascript should be loaded in the head as opposed to the bottom of the document. This way we are sure it is loaded before the javascript/html want to run.

Preliminary measurements put the esp power between 50 and 100 mA. Power is not a concern for us, but I thought it would be interesting to know.

Since we like pictures:

Obligatory "Hello world" from the ESP
![Image](http://i.imgur.com/ExDV4ep.png)

Functional interface to scan WiFi networks and configure the ESP to connect to one
![Image](http://i.imgur.com/QAhj0iE.png)

For tomorrow: Henry is bringing in new (FCC certified) ESP8266-03 chips that we will start to develop primarily for. This will change the game slightly, but we should be able to use our already existing source and cross compile fairly easily.

## Webserver

I tried grappling with more automation features with our webserver. I am at the point now where I can get git to send a POST command to an API endpoint `/gitupdate/` on the server that will run a small script to essentially call `git pull`. The end result is something close to full automation, but a problem still lies in the fact that some of the time, server code will change that causes the uWSGI service to require a reboot before changes take effect.

This is different than just calling `git pull`. That command works so easily because I set up permissions on the web root for `www-data`, our nginx user for the web server. To restart uWSGI, the following command must be run:

    sudo service uwsgi restart

The problem lies in that this command requires `sudo`. Right off the bat, a couple concerns arise. Do I want a command that requires superuser priviledges to run from an API endpoint? Is it even possible to automate a `sudo` command? These questions I'll try to answer tomorrow.

# 1-9-15

## Webserver

### Zoomcharts

Today the ticket was resolved. Turns out I had downloaded an older version of Zoomcharts somehow when converting to a free license. I was able to download the newest version from their website. After testing it out, it seems to work even better than before.

### Github's Webhook Service

After getting the Web Stack code pushed to our repository, I had to come up with a way to get it deployed to the webserver automatically. If I could accomplish this, then any changes to the repository would be automatically deployed to our server, meaning I did not have to log in to the web server to do anything.

First thing that had to be done was get uWSGI redirected to point at the repository instead of the local code located at `/home/ubuntu/seads`. In the home directory, I created a new folder `seads-git` where I cloned the repository into. From here, I had to edit `/home/ubuntu/uwsgi.ini` and update the following line:

    chdir=/home/ubuntu/seads-git/ShR2/Web Stack

This will make our new web root here.

There is extensive [documentation](https://developer.github.com/webhooks/) on Github's website that shows a way to send a POST command to an endpoint on a certain event. We can have the repository send a POST command to the server whenever someone pushes a change to the code.

Some changes were made to the Django REST framework to create the endpoint we would need. In `seads/home/views.py`, a routine was added:

    @csrf_exempt
    def gitupdate(request):
        if request.method == 'POST':
            g = git.cmd.Git("/home/ubuntu/seads-git/ShR2/")
            g.pull()
            return HttpResponse(status=201)
        else: return HttpResponse(status=403)


CSRF exemption is necessary since this POST request is coming from _outside_ the domain.

The url endpoint was created by making modifications to the `seads/seads/urls.py` module:

    ...
    url(r'^gitupdate/$', 'home.views.gitupdate'),
    ...


NOTE: The webhook url in github needs to CHANGE when we eventually migrate domains. It is set to seads.brabsmit.com for now.

## ESP8266

Further testing this morning, I was able to easily recreate the wireless network as seen last night. Once the firmware is flashed, the device is ready for the web server content. This is a .espfs file generated by `make htmlflash` in the esphttpd directory. This command will srape the html folder in this directory and compile the content into an image. It will then upload it to the device. When this finishes, the network "ESP_98A8D2" will form and can be connected to.

If you connect to this network, visiting `http://192.168.4.1/` will bring up a simple webpage with a link to get the ESP connected to a router. I've already configured my ESP to connect to "seads" which is our in-house WAP. From "seads", I can successfully ping the device (500ms response time??).

The html directory can be modified to our heart's content. I'll experiment with adding a few "web" features such as jQuery and Bootstrap to see how much this device can handle. As for right now, it seems pretty functional as is.

If changes are made to the html directory, restarting the device and running `make htmlflash` again should compile and upload the new content.

---

# 1-8-15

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

# 1-7-15

## Webserver

### Zoomcharts

Today I got the [Zoomcharts](zoomcharts.com) license converted from trial to free, which brought up issues with how the chart now looks. I think it's a bug, so I've filed a [ticket](https://zoomcharts.freshdesk.com/support/tickets/107) with their system. Chart development is halted until this resolves. If it doesn't resolve in a reasonable amount of time, I'll have to decide on a new charting library.

## ESP8266

I followed the instructions on [This Page](http://www.xess.com/blog/esp8266-is-alive/) to get the ESP connected to a serial-usb adapter.
![Image](http://www.xess.com/static/media/uploads/blog/devbisme/2014-10-09/V080_V090.png)

I dove into the [Forum](esp8266.com) to start looking at ways to get this thing to do what we want. I'll look into using the "official" GCC compiler in the image provided by [this post](http://www.esp8266.com/viewtopic.php?f=9&t=430) and see where that leads. The virtual machine is up and running, need to install 32 bit eclipse.

(1-8-15)- lubuntu credentials (since I keep forgetting):
* username: esp8266
* password: espressif

# Weekly Reports

## 1-4-15 to 1-10-15

* ESP8266 (25 hours)
  * Began working with this WiFi module. I needed to download a lubuntu distribution and install the [toolchain](https://github.com/esp8266/esp8266-wiki/wiki/Toolchain) to get flashing.
  * Several [changes](#esp8266-1) had to be made to the toolchain to get it to work properly. The makefile commands needed to be updated and paths needed to be changed. These are changes to my specific build, Henry reportedly did not need to change his Makefile.
  * The process to flash the memory and upload the web pages are set forth as follows:
    1. Flash firmware `make flash`
    2. Reset ESP
    3. Flash webpages `make htmlflash`
    4. If broadcasting, done
    5. If not broadcasting, disconnect GPIO0, wait for device to reset
    6. Flash webpages `make htmlflash`
    7. If broadcasting, done
    8. If not broadcasting, goto 5
  * The ESP is at a place right now where it can create an access point, scan for access points, and allow the user to specify which access point to connect to. After it's connected, we can ping it from the access point it connected to. Howerver, the ping latency is 500ms, which could be a problem later.
* Webserver (15 hours)
  * I experienced a bug with Zoomcharts (our charting library) and had to create a support ticket. Chart development was delayed 2 days due to this. The bug was fixed and everything is back on track.
  * GitHub integration - up to this point, the webserver code was modified locally with no version control. I took the time to upload the code to the team's repository and set up a home for it on the server. This involved changing the web's root directory through uwsgi.
  * GitHub's webhook service - I took the time to set up an API endpoint with the server that hooks into GitHub to pull the newest version of the repository whenever it changes. This allows developers to make changes to the web code on their local machine and see the changes reflected immediately after it is pushed so no one needs to log in to the webserver anymore. The only caveat is, at this point, if the code changes something that requires a uwsgi reboot, it must be done manually.

# Weekly Meeting Notes

## 1-12-15

* Administrative: weekly reports are due Sunday nights. They should cover what happened individually over the course of a week, what was completed on the gantt chart (if anything) along with hours worked.
  * The GitHub Wiki is a great resource for documentation, but teaching staff recommends having an engineering notepad for more personal notes and/or calculations on the fly. Not sure how much mileage I would get out of one as I am mainly software.
* Website: generally positive first glance, but most of it is still just a shell for what's to come. There was a lot of feedback on the charting utility, which is great, since it is still in its fledging stages and can be changed fairly easily.
  * Charting: move away from the bar chart, preference is stacked area line chart. This gives the overall impression of disagregated data and how each appliance is independent of each other.
  * Perhaps make the chart more customizable by having a couple different default layouts to choose from.
  * We want to be able to take the stacked area and blow it up so that each device can be looked at separately.
  * The idea about having an appliance be plucked out over a range and inspected is potentially a great feature. If I could develop statistical queries against a multitude of devices, this could be a money saving feature.
* ESP8266: no feedback was given here, I think we are on the right track and should keep going the way we are.


