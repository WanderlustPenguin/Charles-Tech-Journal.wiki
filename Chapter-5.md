## Introduction
***

Campus Network: A collection of two or more interconnected LANs in a limited geographic area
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
***

## ARP Protocol Steps

* 1. Computer 1 checks its ARP cache to determine if it already has the MAC address of computer 2. If yes go to step 6, if no go to step 2
* 2. Computer 1 generates an ARP request message for computer 2, with its own MAC and IP information included.
* 3. Computer 1 broadcasts the ARP request message on its local network.
* 4. Every local network device processes the ARP request message. Computers that are not computer 2 discard the message, computer 2 generates an ARP reply message and updates its ARP cache with computer 1 MAC and IP information.
* 5. Computer 2 sends an ARP reply message directly to computer 1.
* 6. Computer 1 receives the ARP reply message and updates its ARP cache with the MAC and IP of computer 2.
***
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

Store-And-Forward: A mode in which an entire frame of data is received before any decision is made regarding forwarding the data packet to its destination

Cut-Through: A mode in which a data packet is forwarded to the destination as soon as the destination MAC address has been read

Switch Latency: The length of time a data packet takes from the time it enters a switch until it exits



