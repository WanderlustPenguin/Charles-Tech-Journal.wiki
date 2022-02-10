## Lectures
* ARP operates on the LAN
* IP address is 32 bit, also called logical address
* Subnet mask tells you what network it is on and the device ID
* default Gateway- Router IP, Gateway, how to get out of the network, where computers send their data
***
## Lab
* when building a network give all computers a unique IP address and a non unique net mask
* connect the computers to the router/switch with ethernet cables
* have the computers ping each other to make sure they're properly connected
* record the MAC addresses for every device

* when pinging in packet tracer use the closed envelope at the top of the page instead of the ping command for each computer

* to crate a default gateway IP you go into a devices config, hit settings, and input the desired number
* you then repeat the same on a multilayer switch or router, matching the gateway of specific port with the device it connects to
***
Commands
show mac-address-table: shows the MAC of devices connected to a network
tracert: shows the steps of the ping between two devices, good for finding where a ping fails