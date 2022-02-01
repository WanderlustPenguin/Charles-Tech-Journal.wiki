## Introduction
***

Campus Network: A collection of two or more interconnected LANs in a limited geographic area
***
## ARP Protocol Steps

* 1. Computer 1 checks its ARP cache to determine if it already has the MAC address of computer 2. If yes go to step 6, if no go to step 2
* 2. Computer 1 generates an ARP request message for computer 2, with its own MAC and IP information included.
* 3. Computer 1 broadcasts the ARP request message on its local network.
* 4. Every local network device processes the ARP request message. Computers that are not computer 2 discard the message, computer 2 generates an ARP reply message and updates its ARP cache with computer 1 MAC and IP information.
* 5. Computer 2 sends an ARP reply message directly to computer 1.
* 6. Computer 1 receives the ARP reply message and updates its ARP cache with the MAC and IP of computer 2.
***

## Network Bridge

Bridge: A networking device that uses MAC address information to forward data and interconnect LANs

Bridge Table: A list of MAC addresses and port locations for hosts connected to the bridge ports

Association: An indication that the destination address is for a networking device connected to one of the ports on a bridge

Broadcast: A data transmission sent to all connected devices

ARP(Address Resolution Protocol): A protocol that maps IP addresses to its MAC address, a broadcast sent to all hosts connected to the bridge which forwards all broadcasts consists of “Who has this IP address?” is sent to all hosts on the LAN.

Broadcast Storm: An excessive amount of ARP broadcasts, could cause Network Slowdown

Network Slowdown: Degraded network performance

ARP Cache/Table: Temporary storage of MAC addresses recently contacted

Transparent Bridge: A bridge that interconnects two LANs running the same type of protocol

Translation Bridge: A bridge that is used to interconnect two LANs that are operating two different networking protocols

Advantages of Bridges: Easy to install, Does an excellent job of isolating the data traffic in two segments, Relatively inexpensive, Can be used to interconnect two LANs with different protocols and hardware, Reduces collision domains

Disadvantages of Bridges: Works best in low-traffic areas, Forwards broadcasts and is susceptible to broadcast storms

Layer 2 Switch/Multiport Bridge: An improved network technology that provides a direct data connection for network devices in a LAN, improves data transfer efficiency

Multicast: A situation in which messages are sent to a specific group of hosts on a network

Managed Switch: A switch that allows a network administrator to monitor, configure, and manage select network features

CNA(Cisco Network Assistant): A management software tool from Cisco that simplifies switch configuration and troubleshooting

Dynamic Assignment: A process in which MAC addresses are assigned to a port when a host is connected

Static Assignment: A process in which a MAC address has been manually assigned to a switch port

Secure Address: An address with which a switch port automatically disables itself if a device with a different MAC address connects to the port

Aging Time: The length of time a MAC address remains assigned to a port before it gets disconnected

Isolating The Collision Domain: Breaking a network into segments, where a segment is a portion of the network where the data traffic from one part of the network is isolated from the other networking devices

CAM(Content Addressable Memory): A table of MAC addresses and port mapping that a switch uses to identify connected networking devices

Flooding: The term used to describe what happens when a switch doesn’t have the destination MAC address stored in CAM and transmits a packet out all switch ports except for the port where the packet was received

Broadcast Domain: An area in which any network broadcast sent over the network is seen by all networking devices

Store-And-Forward: A mode in which an entire frame of data is received before any decision is made regarding forwarding the data packet to its destination, checks for errors but takes a while

Cut-Through: A mode in which a data packet is forwarded to the destination as soon as the destination MAC address has been read, fast, but doesn't check for errors

Switch Latency: The length of time a data packet takes from the time it enters a switch until it exits

Adaptive Cut-Through: This mode is a combination of the store-and-forward and cut-through modes, cut-through is used until an Error Threshold is reached

Error Threshold: The point at which the number of errors in the data packets has reached a threshold, and the switch changes from cut-through mode to store-and-forward mode

MLS(Multilayer Switch): A switch that operates at layer 2 but functions at the higher layers

Wire Speed Routing: A situation in which data packets are processed as quickly as they arrive
***

## Router

Network Address: Another name for a layer 3 address, zip code

Logical Address: The IP address location of a network and the address location of a host in a network

Port/Router Interface: The physical connection where a router connects to a network

Media Converter: A device used to adapt a layer 1 (physical layer) technology to another layer 1 technology

Jitter: result of variable data packet arrival time, lag

Network Latency: The time it takes Data to go from it's source to it's destination
***

## Interconnecting LAN With Router

Enterprise Network: The network used by a large company

FAO/0,FAO/1: fast ethernet port

SO/0, SO/1: Serial port

outing Table: A table that keeps track of the routes to use for forwarding data to its destination

Gateway Address/default gateway/Router: A networking device that enables hosts in a LAN to connect to networks (and hosts) outside the LAN
***

## Configuring the Network Interface: Auto-Negotiation

Auto negotiation: A protocol used by interconnected electronic devices to negotiate the most effective link speed, done by both devices sharing their link capabilities with each other and using the shared information to establish the fastest possible link speed, done by ethernet cables when they first connect

Auto Link advantages: Useful in LANs that have multiple users with multiple connection capabilities, The auto-negotiation feature can maximize the data links’ throughput

Auto Link Disadvantages: Not recommended for fixed data links such as the backbone in a network, A failed negotiation on a functioning link can cause a link failure

FLP(Fast Link Pulse):A burst that carries configuration information between each end of a data link

Full Duplex: A mode in which a communications device can transmit and receive at the same time

Half Duplex: A mode in which a communications device can transmit or receive, but not both at the same time
***

## Console Port Connection

RS-232: A serial communications port

DB-9: A 9-pin connector

DB-25:A 25-pin connector

Console Cable: A cable that connects a router’s console port to a computer’s serial port

COM1,COM2: The computer’s serial communication ports

Rollover Cable: A cable with the signals reversed at each end