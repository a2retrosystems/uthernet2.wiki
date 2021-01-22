The Uthernet II and the Raspberry Pi form a great team. Maybe you own an Uthenet II and are looking for ways to expand its capabilities. Or maybe you are interested in the Apple II & Raspberry Pi combo and are looking for a way to connect them in a more straightforward way than with two serial interfaces, two serial cables and two USB-2-Serial dongles.

The following chapters will lead you step-by-step to fully leverage the potential of combining the Uthernet II with the Raspberry Pi. They presume that the Raspberry Pi (RPi) has either an integrated WiFi interface or is equipped with a supported WiFi USB-dongle.

### General RPi Headless Setup

Download the [Raspberry Pi Imager](https://www.raspberrypi.org/software/) and use it to write the latest _Raspberry Pi OS Lite (32-bit)_ to a microSD card.

Eject the microSD card and insert it again to have the new file system recognized. Create two files in the root directory of that file system:

1. An empty file named `ssh` (without any file name extension)
2. A file `wpa_supplicant.conf` with the content below - of course replacing `<my_country>`, `<my_ssid>` and `<my_password>` with your values (`<my_country`> means its _alpha-2 code_ - see e.g. [Wikipedia](https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes))

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<my_country>

network={
 ssid="<my_ssid>"
 psk="<my_password>"
}
```

Eject the microSD card once more, insert it into the RPi and power on the RPi. After some time the green LED stops blinking, then check if the RPi IPv4 address can be determined by mDNS with

```
ping -4 raspberrypi.local
```

If that works, note down the IPv4 address given. If it doesn't work, there are other options to find out the RPi IPv4 address including:

* Your DHCP server (usually running on your WAN router) allows you to look up the IPv4 addresses it has provided. The RPi should show up as `raspberrypi`.
* You attach a display onetime to the HDMI port of the RPi. At the end of the boot the RPi displays a message saying `My IP address is <addr>`.

After you know its IPv4 address you connect to that address with an SSH client. On Windows this is best done using [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Login as user `pi` with the password `raspberry`.

It's a good idea to note down the WiFi IPv4 address of the RPi for further SSH connections.

Finally bring your list of software repositories up to date with

```
sudo apt-get update
```

**Note**: Like every computer running Linux the RPi doesn't like to be just powered off. So either get into the habit of shutting it down cleanly via `sudo halt` or simply keep it powered on all of the time. If you consider both options as a no-go then at least make sure to backup your microSD card after you have configured everything your way. On Windows this can be done using [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/latest/download).

### Wireless Bridge

```
sudo nano /etc/sysctl.conf
```

Remove the `#` from the line below, then save (`Ctrl-O`, Enter) and exit (Ctrl-X).

```
net.ipv4.ip_forward=1
```

Now configure the DHCP Relay Agent with

```
sudo nano /etc/default/dhcp-helper
```

Change the single line into the one below to have it contact your DHCP server via broadcasts on your WiFi network, then save and exit.

```
DHCPHELPER_OPTS="-b wlan0"
```

Then reconfigure your network setup by entering

```
sudo nano /etc/network/interfaces
```

Delete the **whole** content, `copy` the content below into your clipboard and `paste` it into the SSH client, then save and exit. 

```
auto lo
iface lo inet loopback

auto eth0
allow-hotplug eth0
iface eth0 inet manual

auto wlan0
allow-hotplug wlan0
iface wlan0 inet dhcp
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
  post-up /usr/sbin/parprouted eth0 wlan0
  post-down /usr/bin/killall /usr/sbin/parprouted
  # clone the dhcp-allocated IP to eth0 so dhcp-helper will relay for the correct subnet
  post-up /sbin/ip addr add $(/sbin/ip addr show wlan0 | perl -wne 'm|^\s+inet (.*)/| && print $1')/32 dev eth0
  post-down /sbin/ifdown eth0
```

Finally reboot with

```
sudo reboot
```

Now use an Ethernet cable to connect your Apple II directly to the RPi.

Apple II TCP/IP software behaves like it were directly connected to your Ethernet network. Check it out with the Contiki web browser. Download `contiki-apple2.zip` from [Contiki Releases](https://github.com/oliverschmidt/contiki/releases) and extract `contiki-apple2.po` or `contiki-apple2-1.dsk`. Make the disk image accessible from your enhanced //e or IIgs. First run `ETHCONFI.SYSTEM`, then `IPCONFIG.SYSTEM` and finally `WEBBROWS.SYSTEM`.

You can find background information on the wireless bridge on [Bridging Network Connections with Proxy ARP](https://wiki.debian.org/BridgeNetworkConnectionsProxyArp).

### Linux Shell Access

The Apple II can't support the strong encryption used by SSH. Therefore you have to enable unencrypted shell access via Telnet by entering

```
sudo apt-get install telnetd
```

Limit the output to a VT100 terminal to 7-bit ASCII characters with 

```
nano .profile
```

Add the following lines.

```
if [ "$TERM" = "vt100" ]; then
    export LANG=C
fi
```

Download `ip65-apple2.zip`from [IP65 Releases](https://github.com/cc65/ip65/releases) and extract `ip65.dsk`. Make the disk image accessible from your enhanced //e or IIgs. Run `TELNET65`, enter the IPv4 address of the RPi and use the default port. Login as user `pi` with the password `raspberry`. The key combination `Open Apple`+`Q` quits the current connection.

RPi shell access use cases fall into two categories:

* Local tasks on the RPi like

    * Regular clean shutdown via `sudo halt`

    * Almost everything explained on this page

    * Run the _Midnight Commander_:

        First install it with `sudo apt-get install mc`. Run it with `mc`. Use `ESC`+`1` to `ESC`+`0` for F1 to F10.

* Access to remote resources like

    * Shell access to other Linux computers requiring strong encryption with `ssh <hostname>`

    * Surf the web with _w3m_:

        First install it with `sudo apt-get install w3m`. Run it with `w3m <url>`. Read the [w3m MANUAL](http://w3m.sourceforge.net/MANUAL).

    * Download files from the web with `wget <url>`

    * Read and write emails with _Mutt_ or _Alpine_

    * Read and write Usenet articles with _tin_ or _slrn_

You can find background information on [Telnet65](https://github.com/cc65/ip65/wiki/Telnet65).

### File Access

Sooner or later you want to have access to the files on the RPi. From Windows this is best done using the SMB protocol. First install SAMBA with

```
sudo apt-get install samba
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

On Windows enter `\\<IPv4 address of the RPi>\pi` in your _Run_ or _Search_ box. When asked for the credential to connect with enter `<IPv4 address of the RPi>\pi` as user and `raspberry` as password. Now you have access to the directory `/home/pi`on the RPi.

You can map a drive letter to `\\<IPv4 address of the RPi>\pi` and use the _Windows Credential Manager_ to store the credential for future one-click access.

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
