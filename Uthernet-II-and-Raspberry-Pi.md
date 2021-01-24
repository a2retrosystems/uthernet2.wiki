The Uthernet II and the Raspberry Pi form a great team. Maybe you own an Uthenet II and are looking for ways to expand its capabilities. Or maybe you are interested in the Apple II & Raspberry Pi combo and are looking for a way to connect them in a more straightforward way than with two serial interfaces, two serial cables and two USB-2-Serial dongles.

The following chapters will lead you step-by-step to fully leverage the potential of combining the Uthernet II with the Raspberry Pi. They presume that the Raspberry Pi (RPi) has either an integrated WiFi interface or is equipped with a supported WiFi USB-dongle.

### General RPi Headless Setup

Download the [Raspberry Pi Imager](https://www.raspberrypi.org/software/) and use it to write the _Raspberry Pi OS Lite (32-bit)_ to a microSD card.

Eject the microSD card and insert it again to have the new file system recognized. Do three things in the root directory of that file system:

* Add ` ipv6.disable=1` to the single line in the file `cmdline.txt`.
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

Bring up the _Raspberry Pi Software Configuration Tool_ with

```
sudo raspi-config
```

* Select `1 System Options`-> `S4 Hostname` and change the hostname from `raspberrypi` to `apple2`.
* Select `5 Localisation Options` -> `L2 Timezone` and select your timezone.
* Select `<Finish>` to quit and choose `<Yes>` to reboot.

If mDNS works for you, you can from now on connect to the RPi via `apple2.local`. Otherwise continue to connect to it via its IPv4 address.

**Note**: Like every computer running Linux, the RPi doesn't like to be just powered off. So either get into the habit of shutting it down cleanly via `sudo halt` or simply keep it powered on all of the time. If you consider both options as a no-go then at least make sure to backup your microSD card after you have configured everything your way. On Windows this can be done using [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/latest/download).

Make sure the RPi is up to date with

```
sudo apt update
sudo apt upgrade
```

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
dhcp-range=10.162.162.162,10.162.162.162,2m
```

Activate NAT (and forwarding of incoming TCP connections on ports 23, 80 and 6502 to the Apple II) with

```
sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
sudo iptables -t nat -A PREROUTING -i wlan0 -p tcp -m multiport --dports 23,80,6502 -j DNAT --to 10.162.162.162
```

Reboot with

```
sudo reboot
```

Use an Ethernet cable to connect the Apple II directly to the RPi. Apple II TCP/IP software behaves like it were directly connected to your network. Check it out with the Contiki web browser.

Download `contiki-apple2.zip` from [Contiki Releases](https://github.com/oliverschmidt/contiki/releases) and extract `contiki-apple2.po` or `contiki-apple2-1.dsk`. Make the disk image accessible to your Apple II. First run `ETHCONFI.SYSTEM`, then `IPCONFIG.SYSTEM` and finally `WEBBROWS.SYSTEM`. The key combination `Ctrl`+`C` quits the web browser. Find more information at the [Contiki Wiki](https://github.com/oliverschmidt/contiki/wiki/Apple-II).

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
in.telnetd: ALL EXCEPT 10.162.162.162
```

Limit the output to VT100 terminals to 7-bit ASCII characters with 

```
nano .profile
```

Add the lines below, then save and exit.

```
if [ "$TERM" = "vt100" ]; then
    export LANG=C
fi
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

Download `ip65-apple2.zip`from [IP65 Releases](https://github.com/cc65/ip65/releases) and extract `ip65.dsk`. Make the disk image accessible to your Apple II. Run `TELNET65`, enter `10.10.10.10` and use the default port. The key combination `Open Apple`+`Q` quits the current connection. Find more information at the [IP65 Wiki](https://github.com/cc65/ip65/wiki/Telnet65).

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

### File Access

Sooner or later you want to have access to the files on the RPi. From Windows this is best done using the SMB protocol. First install SAMBA with

```
sudo apt install samba
```

Then allow the user `pi` to access files via the SMB protocol with

```
sudo smbpasswd -a pi
raspberry
raspberry
```

SAMBA has __many__ configuration options. However for the minimal setup enter

```
sudo nano /etc/samba/smb.conf
```

Change in the already existing section `[homes]` the already existing parameter `read only` from `yes` to `no`.

```
[homes]
   read only = no
```

Save and exit. Then activate your change with

```
sudo systemctl restart smbd
```

On Windows enter `\\<RPi IPv4 address>\pi` in your _Run_ or _Search_ box. When asked for the credential to connect with enter `<RPi IPv4 address>\pi` as user and `raspberry` as password. Now you have access to the directory `/home/pi` on the RPi.

You can map a drive letter to `\\<RPi IPv4 address>\pi` and use the _Windows Credential Manager_ to store the credential for future one-click access.

### Virtual ProDOS Drive

You can run the _Apple Disk Transfer ProDOS_ (ADTPro) server on the RPi. Beside transferring disks with the traditional ADTPro client it allows to create an [ADTPro Virtual Drive](http://adtpro.sourceforge.net/vdrive.html). The virtual drive for the Uthernet II offloads the TCP/IP processing from your Apple II which allows the driver code to be small enough to load right into ProDOS (replacing there the Disk II driver code).

The ADTPro server is written in Java so to install a Java SE run-time enter

```
sudo apt-get install oracle-java7-jdk
```

The ADTPro server is a GUI program that when running on Linux requires an X11 display - which Jessie Lite doesn't offer. Therefore install a virtual (invisible) X11 display with

```
sudo apt-get install xvfb
```

Then download the ADTPro 2.0.2 archive (or a later version) by entering

```
wget -O ADTPro-2.0.2.tar.gz https://sourceforge.net/projects/adtpro/files/adtpro/ADTPro-2.0.2/ADTPro-2.0.2.tar.gz/download
```

Finally unpack the ADTPro archive with
 
```
tar -xf ADTPro-2.0.2.tar.gz
```

Now you can start the ADTPro server (using the invisible display) by entering

```
ADTPro-2.0.2/adtpro.sh headless ethernet
```

**Note**: You can safely ignore errors regarding the RXTX library.

Make the disk image `ADTPro-2.0.2/dsks/VDRIVE-2.0.2.DSK` accessible from your Apple II. If doing so usually involves Windows you can access the disk image using the [File Access](#file-access). First run `VEDRIVE.SETUP` and enter the IPv4 address of the RPi when asked for the ADTPRO SERVER ADDRESS. Then run `VEDRIVE` to actually load the Virtual Ethernet Drive driver code. Now you have two virtual drives in slot 1. They are mapped to the disk images `ADTPro-2.0.2/disks/Virtual.po` and `ADTPro-2.0.2/disks/Virtual2.po`.

The ADTPro server isn't designed to allow for easy "mounting" of different virtual drive disk images. Therefore it's best to replace the 800kB images with 32MB images and consider them as virtual hard disks. From Windows this is best done using [CiderPress](http://a2ciderpress.com/) and the [File Access](#file-access) which allows you to easily add content to the virtual hard disks too.

Note that you can still run [Contiki programs](https://github.com/oliverschmidt/contiki/releases) and have [Linux Shell Access](#linux-shell-access) while the virtual hard disks are active.

You can find background information on [ADTPro Virtual Drive - Ethernet/ProDOS](http://adtpro.sourceforge.net/vedrive.html).

### Virtual ProDOS Drive Service

You may want to automatically have access to the [Virtual ProDOS Drive](#virtual-prodos-drive) every time you power on the RPi. This is best done by starting the ADTPro server as a systemd service. First create the service unit by entering

```
sudo nano /lib/systemd/system/adtpro.service
```

Enter the following lines, then save and exit.

```
[Unit]
Description=ADTPro Virtual Ethernet Drive
After=multi-user.target

[Service]
Type=idle
ExecStart=/home/pi/ADTPro-2.0.2/adtpro.sh headless ethernet

[Install]
WantedBy=multi-user.target
```

Now enable the service with

```
sudo chmod 644 /lib/systemd/system/adtpro.service
sudo systemctl enable adtpro.service
```

Instead of rebooting you can start the service right away with

```
sudo systemctl start adtpro.service
```

To check if the service runs as expected enter

```
systemctl status adtpro.service
```
