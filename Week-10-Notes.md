## Lectures

* Dynamic Routing: routers that can change the routes over time, used by smarter computers, they do this by telling each other what networks each router can access
* For static you need Net address, Subnet mask, and next hop IP
* interior gateway protocols are LAN to LAN, in smaller network, they are private
* exterior gateway protocols are for things like going from LAN to the internet, they are public
* Dynamic routes can be distant vector/link or link state protocol
* Link state protocols: dynamic and interior, if the router link changes(i.e a new network) than the affected routers tell their neighbors what they can access, uses OSPF
* distant vector/link: send new router tables if anything is new every certain period of time, can slow the network, very noisy, contains RIP routing
* RIP routing: configuring your router to tell it which networks are directly connected to it
* Open Slash Pass First:

***
## Labs
***
## Commands
* #enable
* #config terminal
* #route rip
* #version 2
* #network (network numbers): the above are how you input RIP routing directly connected routers into the router

