### General Headless Setup

You need a microSD card that has a single FAT32 partition. If you have used a microSD card in a RPi before then it is **not** in a usable state. Rather you need to remove the existing partitions and replace them with a new single one. On Windows this can be done using the command line tool `diskpart` that comes with Windows.

Download the latest [Rasbian image](https://www.raspberrypi.org/downloads/raspbian/). At the time of writing this is _Jessie Lite from 2017-04-10_. Use [Etcher](https://etcher.io/) to Flash the Rasbian image to the microSD card.

Eject the microSD card and insert it again to have the new file system (named `boot`) recognized. Create an empty file named `ssh` (without any file name extension) in the root directory of that `boot` file system. Unmount the file system, eject the microSD card once more and insert it into the RPi.

The RPi has to be connected onetime with an Ethernet cable to your network. You need to know the IPv4 address it gets from your DHCP server. There are two options to learn that IPv4 address:
* Your DHCP server (usually running on your WAN router) allows you to look up the IPv4 addresses it has provided. The RPi should show up as `raspberrypi`.
* You attach a display onetime to the HDMI port of the RPi. At the end of the boot the RPi displays a message saying `My IP address is <addr>`.

After you powered on the RPi and know its IPv4 address you connect to that address with an SSH client. On Windows this is best done using [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Login as user `pi` with the password `raspberry`.

In order to connect the RPi to your WiFi network enter

```
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```

Add the lines below (replacing `<my_ssid>` and `<my_password>` with your values of course)

```
network={
    ssid="<my_ssid>"
    psk="<my_password>"
}
```

Save the file with `Ctrl-O`, `Enter` and quit nano with `Ctrl-X`. Then activate your change with

```
sudo wpa_cli reconfigure
```

Wait a few seconds to allow the RPi to join your WiFi network. Then enter

```
ifconfig wlan0
```

The output needs to contain an IPv4 address after `inet addr`. Open a second SSH connection to that address and login. Now you're done with the Ethernet connection. Close the first SSH connection and disconnect the Ethernet cable.

It's a good idea to note down the WiFi IPv4 address of the RPi for further SSH connections.

Now finalize the general RPi setup by entering

```
sudo raspi-config
```

Choose `Advanced Options` and then `Expand Filesystem`. Choose to reboot now when asked so. Wait for the reboot, connect and login again. Then enter

```
df -h
```

The line `/dev/root` needs to show a `Size` roughly matching the size of the microSD card.

**Note**: Like every computer running Linux the RPi doesn't like to be just powered off. So either get into the habit of shutting it down cleanly via `sudo halt` or simply keep it powered on all of the time. If you consider both options as a no-go then at least make sure to backup your microSD card after you have configured everything your way. On Windows this can be done using [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/latest/download).

### Wireless Bridge

```
sudo apt-get install parprouted dhcp-helper
```

```
sudo systemctl disable dhcpcd
```

```
sudo nano /etc/sysctl.d/local.conf
```

Remove `#` from line

```
net.ipv4.ip_forward=1
```

```
sudo nano /etc/default/dhcp-helper
```

Change single line into

```
DHCPHELPER_OPTS="-b wlan0"
```

```
sudo nano /etc/network/interfaces
```

Replace content with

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

Reboot with
```
sudo reboot
```

Further information [Bridging Network Connections with Proxy ARP](https://wiki.debian.org/BridgeNetworkConnectionsProxyArp)

### Linux Shell Access

```
sudo apt-get install telnetd
```

```
nano .profile
```

Add lines

```
if [ "$TERM" = "vt100" ]; then
    export LANG=C
fi
```

Download `ip65.dsk`from [IP65 Releases](https://github.com/oliverschmidt/ip65/releases)
