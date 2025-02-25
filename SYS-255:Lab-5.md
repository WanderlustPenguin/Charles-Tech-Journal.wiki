## Cables
* set cables on vsphere
* FW- adapter 1 is WAN, 2 is LAN
* others- set to LAN
***
## FW setup
* upon bootup type 1 to enter interface setup
* set em0 to WAN and em1 to LAN
* type 2 to enter IP configuration for interfaces
* WAN: 10.0.17.118/24, upstream gateway 10.0.17.2
* LAN: 10.0.5.2/24, no upstream gateway

***
## wks01 setup
* set up IP address, IP Address:  10.0.5.100, Netmask: 255.255.255.0, Gateway+DNS: 10.0.5.2
* go to browser and search http://10.0.5.2
* login is admin, pfsense
* set hostname and server name (charlie.local)
* primary DNS 8.8.8.8, secondary 1.1.1.1
* unblock RFC 1918

***
## DHCP setup

***
### AD01 setup
* set up IP in server manager- IP Address:  10.0.5.5, Netmask: 255.255.255.0, Gateway+DNS: 10.0.5.2 
* start ADDS in server manager- Manage, add features, Active Directory Domain Service
* Set forest root domain controller to charlie.local when prompted
* set up DSRM password from password list

* go to DNS in server manager, right click the server name, and enter DNS manager
* check if setting up DHCP server first automatically populated lookup zones and if not use notes to fill in devices in 'forward lookup zone, charlie.local, right click then create new A/AAAA host'

* go to AD DS in server manager, right click the server name, and enter active directory users and computers
* right click users, new, user
* create charlie.ward-adm user and uncheck the option to force new password creation
* right click charlie.ward-adm, add to group, domain admins

***
## wks01 setup 2

* lab2 has set to dns