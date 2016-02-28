```
root@site103:/# /etc/init_mesh_net restart
Stopping custom network script
[ 6681.254643] br0: port 3(wifi1) entering forwarding state
[ 6681.318552] br0: port 2(wifi0) entering forwarding state
[ 6681.514042] eth0: remaining active for wake-on-lan
[ 6682.674865] br0: port 1(eth0) entering disabled state
[ 6682.770326] br0: port 2(wifi0) entering disabled state
[ 6682.884619] br0: port 3(wifi1) entering disabled state
killall: olsrd: no process killed
Starting custom network script
Creating an adhoc interface phy0 adhoc0
UP an adhoc interface adhoc0 10.0.103.2 16 6 11g
Translating into freq channel 6 mode 11g
Operating on channel 6
Operating at freq 2437
Creating an AP interface phy0 wifi0 11g 6
Starting hostapd for wifi0
Configuration file: /tmp/wifi0.conf
Using interface wifi0 with hwaddr 00:0c:42:6b:96:dd and ssid '103-0'
Creating an adhoc interface phy1 adhoc1
UP an adhoc interface adhoc1 10.0.103.3 16 11 11g
Translating into freq channel 11 mode 11g
Operating on channel 11
Operating at freq 2462
Creating an AP interface phy1 wifi1 11g 11
Starting hostapd for wifi1
Configuration file: /tmp/wifi1.conf
Using interface wifi1 with hwaddr 00:0c:42:6c:3d:c9 and ssid '103-1'
UP bridge 10.103[ 6699.516415] eth0: DSPCFG accepted after 0 usec.
.1.1 16
[ 6699.725795] device wifi0 entered promiscuous mode
[ 6699.878215] device wifi1 entered promiscuous mode
[ 6701.025338] br0: port 3(wifi1) entering forwarding state
[ 6701.089146] br0: port 3(wifi1) entering forwarding state
[ 6701.152890] br0: port 2(wifi0) entering forwarding state
[ 6701.216652] br0: port 2(wifi0) entering forwarding state
killall: dnsmasq: no process killed
killall: olsrd: no process killed
 
 *** olsr.org -  0.6.2-git_-hash_712dcd4a9cbcd14496a65996301e8e74  - ***
 Build date: 2012-06-20 06:38:49 on qrmonitor.cs.ucdavis.edu
 http://www.olsr.org
 
Parsing file: "/etc/olsrd.conf"
Debug level: 9
IpVersion: 4
Clear screen disabled
Noint set to 1
        IPC host: 127.0.0.1
Hysteresis disabled
Hysteresis Scaling: 0.50
Hysteresis UpperThr: 0.80
Hysteresis LowerThr: 0.30
Link quality level 2
Pollrate 0.05
NIC Changes Pollrate 3.00
TC redundancy 2
MPR coverage 3
setting ifs_in_curr_cfg = 0
        HELLO interval: 2.00
        HELLO validity: 20.00
        TC interval: 5.00
        TC validity: 30.00
        MID interval: 5.00
        MID validity: 30.00
        HNA interval: 5.00
        HNA validity: 30.00
HNA IPv4 entry: 10.103.0.0/255.255.0.0
        IPv4 broadcast/multicast : AUTO
        Mode           : mesh
        IPv6 multicast           : ::
        HELLO emission/validity  : 2.00 (d)/20.00 (d)
        TC emission/validity     : 5.00 (d)/30.00 (d)
        MID emission/validity    : 5.00 (d)/30.00 (d)
        HNA emission/validity    : 5.00 (d)/30.00 (d)
        Autodetect changes       : no
        IPv4 broadcast/multicast : AUTO
        Mode           : mesh
        IPv6 multicast           : ::
        HELLO emission/validity  : 2.00 (d)/20.00 (d)
        TC emission/validity     : 5.00 (d)/30.00 (d)
        MID emission/validity    : 5.00 (d)/30.00 (d)
        HNA emission/validity    : 5.00 (d)/30.00 (d)
        Autodetect changes       : no
        IPv4 broadcast/multicast : AUTO
        Mode           : mesh
        IPv6 multicast           : ::
        HELLO emission/validity  : 2.00 (d)/20.00 (d)
        TC emission/validity     : 5.00 (d)/30.00 (d)
        MID emission/validity    : 5.00 (d)/30.00 (d)
        HNA emission/validity    : 5.00 (d)/30.00 (d)
        Autodetect changes       : no
 *** olsrd configuration ***
Debug Level      : 9
IpVersion        : 4
No interfaces    : ALLOWED
TOS              : 0xc0
OlsrPort          : 0x2ba
RtTable          : 254
RtTableDefault   : 254
RtTableTunnel    : 254
Willingness      : 3
IPC connections  : 0
        Host 127.0.0.1
Pollrate         : 0.05
NIC ChangPollrate: 3.00
TC redundancy    : 2
MPR coverage     : 3
LQ level         : 2
LQ fish eye      : 1
LQ aging factor  : 0.050000
LQ algorithm name: default
NAT threshold    : 1.000000
Clear screen     : no
Use niit         : yes
Smart Gateway    : no
SmGw. Allow NAT  : yes
Smart Gw. Uplink : both
SmGw. Uplink NAT : yes
Smart Gw. speed  : 128 kbit/s up, 1024 kbit/s down
# Smart Gw. prefix : ::/0
 InterfaceDefaults: 
        IPv4 broadcast/multicast : AUTO
        Mode           : mesh
        IPv6 multicast           : ff02::6d
        HELLO emission/validity  : 2.00/20.00
        TC emission/validity     : 5.00/300.00
        MID emission/validity    : 5.00/300.00
        HNA emission/validity    : 5.00/300.00
        Autodetect changes       : yes
 dev: "adhoc0"
        IPv4 broadcast/multicast : AUTO (d)
        Mode           : mesh (d)
        IPv6 multicast           : ff02::6d (d)
        HELLO emission/validity  : 2.00/20.00
        TC emission/validity     : 5.00/30.00
        MID emission/validity    : 5.00/30.00
        HNA emission/validity    : 5.00/30.00
        Autodetect changes       : yes (d)
 dev: "adhoc1"
        IPv4 broadcast/multicast : AUTO (d)
        Mode           : mesh (d)
        IPv6 multicast           : ff02::6d (d)
        HELLO emission/validity  : 2.00/20.00
        TC emission/validity     : 5.00/30.00
        MID emission/validity    : 5.00/30.00
        HNA emission/validity    : 5.00/30.00
        Autodetect changes       : yes (d)
 dev: "br0"
        IPv4 broadcast/multicast : AUTO (d)
        Mode           : mesh (d)
        IPv6 multicast           : ff02::6d (d)
        HELLO emission/validity  : 2.00/20.00
        TC emission/validity     : 5.00/30.00
        MID emission/validity    : 5.00/30.00
        HNA emission/validity    : 5.00/30.00
        Autodetect changes       : yes (d)
Not using hysteresis
HNA4 entries:
        10.103.0.0/255.255.0.0
```