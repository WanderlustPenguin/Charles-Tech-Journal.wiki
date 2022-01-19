LAN(Local Area Network): a Network of users that share computer resources a limited area

Protocol: A set of rules established for users to share information

Topology: The "architecture" of a network, used to connect the network equipment to each other

Deterministic Network: a network to which access is provided at regular fixed time intervals, such as a token ring network

Broadcast: Transmission of data by a hub to all devices connected to its ports
***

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

## OSI

OSI(Open Systems Interconnect) Model: A standardized model containing 7 layers, intended to ensure different networks are compatible with each other

Layer 1-Physical: Provides the electrical and mechanical connection to the network

Layer 2-Handles error recovery, flow control (synchronization), and sequencing (which terminals are sending and which are receiving), MAC layer

***

IEEE(Institute of electrical and electronics engineers): One of the major standard setting bodies for technological development