Walkthrough: https://youtu.be/JxH-qxOjzS0?si=pj51JAmTEfWI4tMO

* sudo hostnamectl set-hostname lets you set actual names for devices

* logger -n (logger IP) -P (port#, set up as 514) "text goes here" sends the logger a test message

## FW01

* set up network 1 WAN, network 2 DMZ, network 3 LAN

* configure, commit, save

* set interfaces ethernet eth(0/1/2) description SEC350-(WAN/DMZ/LAN) helps keep track of which interface connects to what

* set system name-server 10.0.17.2 sets the gateway and DNS to the firewall

* configure forwarding from DMZ to WAN
* set nat source rule 10 decription "NAT from DMZ to WAN"
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 172.16.50.0/29
* set nat source rule 10 translation address masquerade

* configure DNS forwarding
* set service dns forwarding listening-address 172.16.50.2
* set service dns forwarding allow-from 172.16.50.0/29
* set service dns forwarding system

* set up log forwarding
* set system syslog host 172.16.50.5 facility all level info

* 

***
## RW01

* on WAN

* set up another account with different password

* go to network connection, address 10.0.17.26, netmask /24, default gateway 10.0.17.126, DNS 10.17.0.2

* set up in terminal: /etc/netplan/01-netcf.yaml, then edit in the info in the picture (picture not included in github)

* ssh charlie@(ip) lets you ssh into other devices

***
## WEB01



***
## LOG01