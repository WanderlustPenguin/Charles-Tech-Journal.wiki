(walkthrough)
https://www.youtube.com/watch?v=chi8JYeoYWk

## FW01
* Set up fw01 to connect to both LAN and WAN in vsphere by clicking edit settings and setting the first adapter to WAN and the second to LAN

* Upon bootup, type 1 to start process of activating interfaces (EM0=WAN,EM1=LAN) then type 2 to begin setting the ip addresses for the interfaces

* No DMCP or IPv6
* WAN ip set as 10.0.17.118/24, with upstream gateway of 10.0.17.2
* LAN ip set as 10.0.5.2, no upstream gateway

***

## WKS01

* Set WKS01 to be on LAN connection only in Vsphere

* Go to network sharing center in device, then ethernet settings, properties, IPv4 properties

* IP 10.0.5.100, net mask 255.255.255.0, default gateway/preferred DNS 10.0.5.2

* use web browser to go to 10.0.5.2 (pfsense), login is admin, pfsense

* set up pfsense. hostname fw1-charlie, domain charlie.local, override DNS on, Block Bogon networks on

***

## New/Important Terms

* pfsense- open source firewall software. Released in 2006. -https://media.ccc.de/v/denog10-22-opnsense-the-open-firewall-for-your-datacenter#t=130

* Default Gateway- the device that connects a network to other networks/ the internet. -https://www.geeksforgeeks.org/default-gateway-in-networking/

* Upstream Gateway- a device given priority to serve as a default gateway. -https://docs.opnsense.org/manual/gateways.html