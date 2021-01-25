The Uthernet II and the Raspberry Pi form a great team. Maybe you own an Uthenet II and are looking for ways to expand its capabilities. Or maybe you are interested in the Apple II & Raspberry Pi combo and are looking for a way to connect them in a more straightforward way than with two serial interfaces, two serial cables and two USB-2-Serial dongles.

The following chapters will lead you step-by-step to fully leverage the potential of combining the Uthernet II with the Raspberry Pi. They presume that the Raspberry Pi (RPi) has either an integrated WiFi interface or is equipped with a supported WiFi USB-dongle.

### General RPi Headless Setup

Download the [Raspberry Pi Imager](https://www.raspberrypi.org/software/) and use it to write the _Raspberry Pi OS Lite (32-bit)_ to a microSD card.

Eject the microSD card and insert it again to have the new file system recognized. Do three things in the root directory of that file system:

* Add `ipv6.disable=1` to the single line in the file `cmdline.txt`.
* Create an empty file named `ssh` (without any file name extension).
* Create a file `wpa_supplicant.conf` with the content below - of course replacing `<my_country>`, `<my_ssid>` and `<my_password>` with your values (`<my_country`> means its _alpha-2 code_ - see e.g. [Wikipedia](https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes))

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<my_country>

network={
    ssid="<my_ssid>"
    psk="<my_password>"
}
```

Eject the microSD card once more, insert it into the RPi and power on the RPi. After some time the microSD card activity LED slows down significantly, then check if the RPi IPv4 address can be determined by mDNS with

```
ping raspberrypi.local
```

If that works for you, note down the IPv4 address given. If it doesn't work, there are other options to find out the RPi IPv4 address including:

* Your DHCP server (usually running on your WAN router) allows you to look up the IPv4 addresses it has provided. The RPi should show up as `raspberrypi`.
* You attach a display onetime to the HDMI port of the RPi. At the end of the boot the RPi displays a message saying `My IP address is <addr>`.

Connect to the RPi via its IPv4 address with an SSH client. On Windows this is best done using [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Login as user `pi` with the password `raspberry`.

Get rid of the SSH warning by changing the password with

```
sudo passwd pi
```

Bring up the _Raspberry Pi Software Configuration Tool_ with

```
sudo raspi-config
```

* Select `1 System Options`-> `S4 Hostname` and change the hostname from `raspberrypi` to `apple2`.
* Select `5 Localisation Options` -> `L2 Timezone` and select your timezone.
* Select `<Finish>` to quit and choose `<Yes>` to reboot.

If mDNS works for you, you can from now on connect to the RPi via `apple2.local`. Otherwise continue to connect to it via its IPv4 address.

Make sure the RPi is up to date with

```
sudo apt update
sudo apt upgrade
```

**Note**: Like every computer running Linux, the RPi doesn't like to be just powered off. So either get into the habit of shutting it down cleanly via `sudo halt` or simply keep it powered on all of the time. If you consider both options as a no-go then at least make sure to backup your microSD card after you have configured everything your way. On Windows this can be done using [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/latest/download).

### NAT Router

Enable IPv4 packet forwarding with 

```
sudo nano /etc/sysctl.conf
```

Remove the `#` from the line below, then save (`Ctrl-O`, Enter) and exit (`Ctrl-X`).

```
net.ipv4.ip_forward=1
```

Provide a static IPv4 address for the Ethernet interface with

```
sudo nano /etc/dhcpcd.conf
```

Add the lines below, then save and exit.

```
interface eth0
static ip_address=10.10.10.10/8
```

Install, activate and configure _Dnsmasq_, a lightweight DHCP and DNS server, with

```
sudo apt install dnsmasq
sudo systemctl enable dnsmasq
sudo nano /etc/dnsmasq.conf
```

Add the lines below, then save and exit.

```
interface=eth0
dhcp-range=10.20.30.40,10.20.30.40,2m
```

Activate NAT (and forwarding of incoming TCP connections on ports 23, 80 and 6502 to the Apple II) with

```
sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
sudo iptables -t nat -A PREROUTING -i wlan0 -p tcp -m multiport --dports 23,80,6502 -j DNAT --to 10.20.30.40
```

Install and use NAT persistence with

```
echo iptables-persistent iptables-persistent/autosave_v4 boolean true | sudo debconf-set-selections
echo iptables-persistent iptables-persistent/autosave_v6 boolean false | sudo debconf-set-selections
sudo apt install iptables-persistent
```

Reboot with

```
sudo reboot
```

Use an Ethernet cable to connect the Apple II directly to the RPi. Apple II TCP/IP software behaves like it were directly connected to your network. Check it out with the Contiki web browser.

Download `contiki-apple2.zip` from [Contiki Releases](https://github.com/oliverschmidt/contiki/releases) and extract `contiki-apple2.po` or `contiki-apple2-1.dsk`. Make the disk image accessible to the Apple II. First run `ETHCONFI.SYSTEM`, then `IPCONFIG.SYSTEM` and finally `WEBBROWS.SYSTEM`. Use `Ctrl`+`C` to quit the web browser. Find more information in the [Contiki Wiki](https://github.com/oliverschmidt/contiki/wiki/Apple-II).

**Note**: When you want to connect to a server type program on the Apple II (like the Contiki web server or the Contiki Telnet server) you can't use the IPv4 address shown on the Apple II (`10.20.30.40`). Rather you have to connect to the WiFi IPv4 address of the RPi (the one you connect to with the SSH client). By default these connections are limited to the TCP ports `23`, `80` and `6502`.

### Linux Shell Access

The Apple II can't support the strong encryption used by SSH. Therefore you have to install Telnet for unencrypted shell access with

```
sudo apt install telnetd
```

Limit Telnet access to connections from the Apple II with

```
sudo nano /etc/hosts.deny
```

Add the line below, then save and exit.

```
in.telnetd: ALL EXCEPT 10.20.30.40
```

Limit VT100 terminal output to 7-bit ASCII characters with 

```
nano .profile
```

Add the lines below, then save and exit.

```
if [ "$TERM" = "vt100" ]; then
    export LANG=C
fi
```

Remove the _Message of the Day_ with

```
sudo rm /etc/motd
```

Create an autologin script for user `pi` with

```
sudo nano /usr/local/bin/autologin
```

Add the lines below, then save and exit.

```
#!/bin/sh
/bin/login -f pi
```

Make the script executable with

```
sudo chmod +x /usr/local/bin/autologin
```

Activate the autologin with

```
sudo nano /etc/inetd.conf
```

Find the line below

```
telnet          stream  tcp     nowait  telnetd /usr/sbin/tcpd  /usr/sbin/in.telnetd
```

and change it into the line below, then save and exit.

```
telnet          stream  tcp     nowait  root    /usr/sbin/tcpd  /usr/sbin/in.telnetd -L /usr/local/bin/autologin
```

Reboot with

```
sudo reboot
```

Download `ip65-apple2.zip`from [IP65 Releases](https://github.com/cc65/ip65/releases) and extract `ip65.dsk`. Make the disk image accessible to the Apple II. Run `TELNET65`, enter `10.10.10.10` and use the default port. Use `Open Apple`+`Q` to quit the current connection. Find more information in the [IP65 Wiki](https://github.com/cc65/ip65/wiki/Telnet65).

RPi shell access use cases fall into two categories:

* Local tasks on the RPi like

    * Regular clean shutdown via `sudo halt`

    * Almost everything explained on this page

    * Run the _Midnight Commander_:

        First install it with `sudo apt install mc`. Run it with `mc`. Use `ESC`+`1` to `ESC`+`0` for F1 to F10.

* Access to remote resources like

    * Shell access to other Linux computers requiring strong encryption with `ssh <hostname>`

    * Surf the web with _w3m_:

        First install it with `sudo apt install w3m`. Run it with `w3m <url>`. Read the [w3m MANUAL](http://w3m.sourceforge.net/MANUAL).

    * Download files from the web with `wget <url>`

    * Read and write emails with _Mutt_ or _Alpine_

    * Read and write Usenet articles with _tin_ or _slrn_
