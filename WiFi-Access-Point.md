To make debugging easier (and potentially as a later point of control), the WiFi network of the RPi
has been setup to create an access point that can be connected to. 

Ideally this would be used to stream the log files (using existing open source projects) so that these
can be accessed during development.

Setting up the access point is described [here](https://thepi.io/how-to-use-your-raspberry-pi-as-a-wireless-access-point/)
```bash
sudo apt-get update
sudo apt-get install hostapd dnsmasq
```

Stop the installed services
```bash
sudo systemctl stop hostapd
sudo systemctl stop dnsmasq
```

This section doesn't appear to be needed any more
Setting up the network adaptor (from https://sirlagz.net/2012/08/09/how-to-use-the-raspberry-pi-as-a-wireless-access-pointrouter-part-1/)
sudo nano /etc/network/interfaces

Setup `wlan0` to be 
iface wlan0 inet static
address 192.168.250.1
netmask 255.255.255.0

**Note:** This is very important as many guides assumes the wired Ethernet is assigned an IP address and things are linking
through (I think). 

Edit the local DHCP config
```bash
sudo nano /etc/dhcpcd.conf
```

Then add to the end
```bash
# Add a static configuration for the wlan0
interface wlan0
static ip_address=192.168.250.1/24
denyinterfaces eth0
denyinterfaces wlan0
nohook wpa_supplicant
```

Not sure if the `nohook` is needed, from: https://pimylifeup.com/raspberry-pi-wireless-access-point/

Setup the DHCP server (`dnsmasq`)

First copy the existing config file for reference and then open a new file
```bash
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
sudo nano /etc/dnsmasq.conf
```

Paste these lines
```bash
interface=wlan0
  dhcp-range=192.168.250.11,192.168.250.30,255.255.255.0,24h

#Allow as a DNS server
domain=local
expand-hosts
local=/local/
```

This will grant addresses in the range 192.168.250.11 to 30 for 24 hours

Setup the `hosts` file with the name of the machine
`sudo nano /etc/hosts`. Then add the following

```bash
#PyBongs WiFi network
192.168.250.1   pybongs
```



Now configure the access point host software (`hostapd`)
```bash
sudo nano /etc/hostapd/hostapd.conf
```

Put in the following information, setup for SSID as `PyBongs` and password as `PyBongs1` (it needs to be 8 characters).
There shouldn't be any trailing spaces in the config!
```bash
interface=wlan0
hw_mode=g
channel=7
wmm_enabled=0
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
ssid=PyBongs
wpa_passphrase=PyBongs1
```

Configure the system to know where the config file we have just created is
```bash
sudo nano /etc/default/hostapd
```

Find the line `#DAEMON_CONF=` and replace it with `DAEMON_CONF="/etc/hostapd/hostapd.conf"`

Following the blog, there is no need to setup the port forwarding to the `eth0` interface. 
Nor any IP table rules.

### Debugging
This page (https://www.raspberrypi.org/forums/viewtopic.php?t=179618) contained the command 
`sudo hostapd -dd /etc/hostapd/hostapd.conf > /tmp/hostapd.log` to view what was happening when the 
WiFi network was not visible.


### Streaming Logs: https://github.com/mthenw/frontail
Installation help (for the nodejs) from here: https://github.com/mthenw/frontail/issues/105

```bash
curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -
sudo apt-get install -y nodejs
```

npm i frontail -g ?? - didn't work from scratch as no npm (sudo apt-get install -y npm)
Setting up frontail to run at startup, add `@reboot frontail -d /home/pi/pybongs/PyBongs.log &` to `crontabe -e`

###
Issues with seeing network, but phone stuck at "authenticating" or "obtaining IP address"
This answer https://raspberrypi.stackexchange.com/a/25970 said the indication of the problem was
dnsmasq-dhcp[2699]: DHCP packet received on wlan0 which has no address
seen with tail -f /var/log/syslog

I did see that and setting up as per https://sirlagz.net/2012/08/09/how-to-use-the-raspberry-pi-as-a-wireless-access-pointrouter-part-1/
(now added above) solved the problem.

## Connecting
After connecting to the PyBongs network, navigate a browser to: `pybongs.local:9001` to get the log information
