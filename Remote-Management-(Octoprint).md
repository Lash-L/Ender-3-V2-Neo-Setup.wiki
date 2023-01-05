Remote Management allows you to 
1. Keep track of your printer progress without being next to it
2. Start, pause, or stop a print remotely
3. Setup a camera to check on your print.
4. Run terminal commands on the printer
5. Manually control your printer

The most popular remote management tool is Octoprint, that is what I use, so that is what I will walk you through.
## Requirements:
* A Device to run Octoprint on (I use a Raspberry pi, but those are hard to come by right now (use [rpilocator](https://rpilocator.com/?instock) to try to find one) Use the Raspberry Pi 3B, 3B+, 4B, or Zero 2, I would recommend with a minimum of 2GB of ram, I would probably go up to 4GB if you can. Or you can buy a [Renewed NUC](https://amzn.to/3GkoPke) - these are becoming increasingly popular with the self-hosted community because they are much more powerful than raspberry pis, they are available, and they aren't much more money. They do however use more energy.
* If using a Raspberry pi:
  * Something to use for storage:
    * Microsd cards work, but do go bad faster than normal and you have end up having to reinstall. but if you do go with a microsd (cheapest option), I would get a nicer microsd such as [Samsung High endurance](https://amzn.to/3jS07jS)
    * M.2 ssd - to run this you need an [enclosure](https://amzn.to/3i86mzH) I found this cheap one on amazon, you will be limited by usb anyways so you don't need anything super high speed. And then you need a [m.2 ssd](https://amzn.to/3VIdRLb) If you plan to run other things on the pi, you may want to increase the size.
  * Power Adapter - Again use a high quality one or you will end up regretting it. For the rpi4 use [Canakit 3.5A usb-c](https://amzn.to/3GG1KtR) for the rpi3 use [Canakit 5A micro-usb](https://amzn.to/3vEvyks)
  * (Optional) [A Camera](https://amzn.to/3ZcvlSN)
* (Optional) If you aren't running a raspberry pi, you need a [Webcam](https://amzn.to/3Cp0Zmj) if you want to be able to watch it print, any old webcam will do just try to find one that will fit a camera holder stl that someone has already made.
* A High quality Data micro-usb cable with ferrite. I recommend this [Monoprice one](https://amzn.to/3Z8Q1LA) Pick what color and length you want

## How to install
There are three installation methods:
### OctoPi
If you are using a raspberry pi, you can use [Octopi](https://github.com/guysoft/OctoPi), but personally, I am typically against installing a custom OS onto a device in a situation like this. You limit yourself. i.e. if you have a 8gb or 4gb raspberry pi, you may want to install some other services on it, such as home assistant or any other self-hosted piece of software. This is a perfectly good solution, but personally, I would recommend just installing a basic headless linux such as ubuntu and using that instead. Since this isn't the solution I would go for, for now I won't put instructions.

### Docker
docker is super straight forward and I am a big fan of this approach.
1. [Install Docker (Steps for Ubuntu)](https://docs.docker.com/engine/install/ubuntu/)
2. Once docker is installed


### Standalone (Easiest in my opinion) Instructions copied from [here](https://community.octoprint.org/t/setting-up-octoprint-on-a-raspberry-pi-running-raspberry-pi-os-debian/2337)
1. Make sure you have python installed (most linux downloads come with it)
2. Run the following commands

~~~
cd ~
sudo apt update
sudo apt install python3 python3-pip python3-dev python3-setuptools python3-venv git libyaml-dev build-essential libffi-dev libssl-dev
mkdir OctoPrint && cd OctoPrint
python3 -m venv venv
source venv/bin/activate
~~~

~~~
pip install pip --upgrade
pip install octoprint
~~~

You may need to run 

~~~
sudo usermod -a -G tty (account-name)
sudo usermod -a -G dialout (account-name)
~~~

~~~
wget https://github.com/OctoPrint/OctoPrint/raw/master/scripts/octoprint.service && sudo mv octoprint.service /etc/systemd/system/octoprint.service
~~~

Adjust the paths to your octoprint binary in /etc/systemd/system/octoprint.service. 
you can do this by running `sudo nano /etc/systemd/system/octoprint.service` Then you should change the username to your username, and then in the path change pi to your username. This script assumes the default username is pi which is no longer allowed by raspberry pi.

Then add the script to autostart using `sudo systemctl enable octoprint.service`.

This will also allow you to start/stop/restart the OctoPrint daemon via

`sudo service octoprint {start|stop|restart}`

Go ahead and start octoprint. access it by going to http://ip-address-of-device:5000 if you don't know the ip address you can get it by running ifconfig in the terminal.

## How to set it up
Now that you have it installed there are a few things you should do.
1. That the Usb end of the usb to micro-usb cable, get it so that the pins inside are facing upward and you can see them. grab some electrical tape, cut it and then using tweezers or anything that will allow you to reach far in, cover the last( far-right) pin with electrical tape. Basically the usb cable will send power to the printer and it will cause you all kinds of issues. By covering that pin, you stop the flow of power to the printer. I originally skipped this step and it caused me issues with my prints failing. you can test this works by plugging the usb into your device, and then plugging the micro-usb into the printer. Then turn off and unplug the printer. If the screen stays on, then power is still coming through the usb and you did not cover it correctly.