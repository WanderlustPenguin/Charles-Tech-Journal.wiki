LAN(Local Area Network): a Network of users that share computer resources a limited area

Protocol: A set of rules established for users to share information

Topology: The "architecture" of a network, used to connect the network equipment to each other

Deterministic Network: a network to which access is provided at regular fixed time intervals, such as a token ring network

Broadcast: Transmission of data by a hub to all devices connected to its ports
***
***
## Network Types

Token Ring Topology: A network topology configured in a logical ring that complements token passing, now a largely unused legacy system

Token Passing: A technique where an electrical token circulates around a network, control of the token lets the user access the network

Flaws With Token Passing: If an error changes the token pattern the token could stop circulating, If one system fails it won't pass the token on to the next system, the token ring network must be temporarily shut down before any device is added or removed from the network, these problems can be mitigated with a token ring hub

Token Ring Hub: A hub that manages the passing of the token in a Token Ring network instead of relying on individual machines
***

Bus Topology: A system where all devices share a single cable(like ethernet) for data transmission, largely unused due to inefficiency

Flaws With Bus Topology: All devices see everything that gets sent, devices need to wait for the cable to be unused before sending their own data, if multiple devices send data into the network at the same time the data will combine and become corrupted and unusable
***

Star Topology: A system where devices send their data to a central hub or switch, which connects to every other device in the network, most common LAN used in America

Hub/Multiport Repeater: A central device that broadcasts the data it receives to all devices connected to its ports

Port: The physical input/output interfaces to the networking hardware

Flaws With Star Topology: All data is sent to every device on the network by the hubs broadcasting, this prevents major use of star topology in larger networks unless a switch is used

Switch: A device that remembers the address of every device on the network, and directly connects two communicating devices without broadcasting to all of it's ports, improves the bandwidth efficiency, easy to upgrade to from a hub system
***

Mesh Topology: A system in which all devices in a network are physically connected to every other device, allowing for significant redundancy, uncommon due to complexity and flaws but useful for high reliability applications

Flaws With Mesh Topology: Cable expenses, hardware costs for setup, complexity
***
***

## OSI Model

OSI(Open Systems Interconnect) Model: A standardized model containing 7 layers of focus, intended to ensure different networks are compatible with each other, network admins often describe problems by their layer number

Layer 1-Physical: Provides the electrical and mechanical connection to the network, an example of tech on this layer is network interface cards

Layer 2-Data Link: Handles error recovery, flow control (synchronization), and sequencing (which terminals are sending and which are receiving), MAC layer

MAC(Media Access Control): device addresses, also called ethernet address

Layer 3-Network: Accepts outgoing messages and combines messages or segments into packets, adding a header that includes routing information, protocols happening on this layer include IP(Internet protocols) and IPX(internetwork package exchange)

Layer 4-Transport: Concerned with message integrity between source and destination, also includes segments/reassembles (the packets) and handles flow control, Protocols happening on this layer include TCP(Transmission Control Protocol) and UDP(User Datagram Protocol)

Layer 5-Session: provides the control functions necessary to establish, manage, and terminate the connections, NFES(Network  File  System) occurs on this layer

Layer 6-Presentation: Accepts and structures the messages for the applicatio, translates the message from one code to another if necessary, also responsible for data compression and encryption, two techs on this layer are the NFS(Network File System) and  
SQL(Structured Query Language)

Layer 7-Application: Interacts with application programs that incorporate a communication component such as your Internet browser and email, includes HTTP(Hypertext Transfer Protocol) for web browsing, FTP(File Transfer Protocol) for transferring files, and SMTP(Simple Mail Transfer Protocol) for email transmission
***

## Ethernet LAN / IP Addresses

CSMA/CD: The Ethernet LAN media-access method, carrier sense(looks for any data traffic) multiple access(any device on the LAN can access the network) with collision detection(notices if two devices send out data at the same time), data is exchanged using the frame format, the most common LAN in modern computer networks

Frame: Provides grouping of the information for transmission in a header, data, and trailer
Header: consists of preamble, start frame delimiter, destination and source addresses, and length/type field 
Data: consists of the actual data and any padding necessary to reach a total minimum byte size of 46
Trailer: consists of a 4-byte cyclic redundancy check (CRC) value used for error checking the rest of the frame

NIC(Network Interface Card): The electronic hardware used to interface the computer to the network

MAC/Ethernet/Physical/Hardware/Adapter Address: A unique 6-byte address assigned by the vendor of the network interface card, consists of 12 hexadecimal digits, the first 6 digits are the OUI and the last 6 are a unique value for the OUI that assigned it

OUI(Organizationally Unique Identifier): The first 3 bytes(6 digits) of the MAC address that identifies the manufacturer of the network hardware, assigned by the IEEE

IP address: Unique 32(48?)-bit address that identifies on which network the computer is located as well as differentiates the computer from all other devices on the same network, assigned by IANA

A-class IP Network: governments/very large networks, numbers before first decimal point are network number, begins at 0

B-class IP Network: midsize companies/universities/similar, numbers before second decimal point are network number, begins at 128

C-class IP Network: Small networks, numbers before third decimal point are network number, begins at 192

D-class IP Network: Multicast groups, numbers before first decimal point are network number, begins at 224

Network Number: The portion of the IP address that defines which network the IP packet is originating from or being delivered to, the numbers before the relevant decimal point

Host Number/Address: The portion of the IP address that defines the location of the networking device connected to the network, this is the numbers after the relevant decimal point

Intranet: An internal network that provides file and resource sharing but is not accessed from the Internet

Private Address: IP addresses set aside for use in private intranets, unusable on the internet

IP Internetwork: A network that uses IP addressing for identifying devices connected to the network, can be used with private addresses that are registered with them

TCP/IP(Transmission Control Protocol/Internet Protocol): The protocol suite used for internetworks such as the Internet
***

## Home Networks

Wired Network: Uses cables and connectors to establish the network connection
Advantages: Faster network data transfer speeds(within the LAN), relatively inexpensive to set up, not susceptible to outside interference
Disadvantages: cable connections usually require the use of specialized tools, cable installation can be labor-intensive and expensive

Wireless Network/Wi-Fi(wireless fidelity): Uses radio signals to establish the network connection
Advantages: User mobility, simple installation, no cables
Disadvantages: Security issues, data transfer speed within the LAN can be slower than wired networks

Wireless Router: Device used to interconnect wireless networking devices and to give access to wired devices and establish the broadband Internet connection to the ISP

Range Extender: Device that relays the wireless signals from an access point or wireless router into areas with a weak signal or no signal at all

Hotspot: A limited geographic area that provides wireless access for the public

SSID(Service Set Identifier): Name that is used to identify your wireless network and is used by your access point or wireless router to establish an association(grant a wireless device access to the network)

Firewall Protection: Used to prevent unauthorized access to your network

SPI(Stateful Packet Inspection): Type of firewall that inspects incoming data packets to make sure they correspond to an outgoing request

VPN(Virtual Private Network): Establishes a secure network connection and is a way to protect your LAN’s data from being observed by outsiders

NAT(Network Address Translation): Translates the private IP address to a public address for routing over the Internet

Overloading: Where NAT translates the home network’s private IP addresses to a single public IP address

PAT(Port Address Translation): A port number is tracked with the client computer’s private address when translating to a public address

Port Number: a number attached to packets so the router knows what device to send data to when using NAT

The choice of wired or wireless technology does not impact public access. The data rate for the connection to/from the ISP is the limiting factor for the data transfer rate for public access
***

## LAN Assembly

1. Document devices that will be connected to network and create a diagram for how they'll connect

2. Connect everything together

3.Configure the IP address of each computer based on the assigned addresses
***

## Cable Information/Connecting things

CAT-6:Twisted-pair cables capable of carrying up to 1000Mbps (1 gigabit) of data up to a length of 100 meters

RJ-45:The 8-pin modular connector used with CAT6/5e/5 cable

Crossover: Transmit and receive signal pairs are crossed to properly align the transmit signal on one device with the receive signal on the other device

Straight-through: Transmit and receive signal pairs are aligned end-to-end

Uplink Port: Allows the connection of a switch to another R switch without having to use a crossover cable

Link Light: Indicates that the transmit and receive pairs are properly aligned

Link Integrity Test: Protocol used to verify that a communication link between two Ethernet devices has been established

Link Pulse: Sent by each of the connected devices via the twisted-pair cables when data is not being transmitted to indicate that the link is still up
***

## LAN Troubleshooting

Ping: Command used to test that a device on the network is reachable, uses IMCP, input desired IP address to test connection for specific device

IMCP: Internet Control Message Protocol


***

## Letter Organizations

IEEE(Institute of electrical and electronics engineers): One of the major standard setting bodies for technological development

IANA(Internet Assigned Numbers Authority): The agency that assigns IP addresses to computer networks

WiFi Alliance: An  organization that tests and certifies wireless equipment for compliance with the 802.11x standards
***
***

## Commands

All commands require being in command mode

Ipconfig /all: finds IP and MAC address, or Apple > About this MAC > more info > Network > Built-in Ethernet.

IPconfig: Command used to display the computer’s address

ping -t (ip address): pings specific computer until stopped

to find network information:  Mac OS X: Click  the Apple icon > System Preferences > Network. 

to configure computer: Apple > System Preferences > Network > Network Status, select Built-In Ethernet, Configure IPv4; select Manually.
