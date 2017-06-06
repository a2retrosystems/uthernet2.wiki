### General Headless Setup

You need a microSD card that has a single FAT32 partition. If you have used a microSD card for a RPi before then it is **not** in a usable state. Rather you need to remove the existing partitions and replace them with a new single one. On Windows this can be done using the command line tool `diskpart` that comes with Windows.

Download the latest [Rasbian image](https://www.raspberrypi.org/downloads/raspbian/). At the time of writing this is _Jessie Lite from 2017-04-10_. Use [Etcher](https://etcher.io/) to Flash the Rasbian image to the microSD card.

Eject the microSD card and insert it again to have the new file system (named `boot`) recognized. Create an empty file named `ssh` (without any file name extension) in the root directory of that `boot` file system. Unmount the file system, eject the microSD card once more and insert it into the RPi.

The RPi has to be connected onetime with an Ethernet cable to your network. You need to know the IP address it gets from your DHCP server. There are two options to learn the IP address:
* Your DHCP server (usually running on your WAN router) allows you to look up the IP addresses it has provided. The RPi should show up as `raspberrypi`.
* You attach a display onetime to the HDMI port of the RPi. At the end of the boot the RPi displays a message saying `My IP address is <addr>`.

After you powered up the RPi and know its IP address you connect to that IP with a SSH client. On Windows this is best done with [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Login as user `pi` with the password `raspberry`.

