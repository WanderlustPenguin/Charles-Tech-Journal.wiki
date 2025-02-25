## Cables
* set cables on vsphere
* FW- adapter 1 is WAN, 2 is LAN
* others- set to LAN
***
## FW setup

***
## DHCP setup

***
### AD01 setup
* set up IP in server manager- IP Address:  10.0.5.5, Netmask: 255.255.255.0, Gateway+DNS: 10.0.5.2 
* start ADDS in server manager- Manage, add features, Active Directory Domain Service
* Set forest root domain controller to charlie.local when prompted
* set up DSRM password from password list

* go to DNS in sever manager, right click the server name, and enter DNS manager
* check if setting up DHCP server first automatically populated lookup zones and if not

***
## wks01 setup