### Function of Layer 3

Primary job is delivering messages between devices -- including those on different networks. In most data networks, IP is the primary protocol used

### Internet Protocol - Important Functions

Addressing - Mechanism to identify both the network address, as well as a unique host address of a device interface

Routing/indirect Delivery 
* Final destination of a packet and often on a distant network
* NIC to NIC - Layer 2 transmission - won't work in the case of a distant network
* Therefore, datagram must be delivered indirectly, intermediary devices (routers) route the packet using IP addresses

Fragmentation and Reassembly:
* Layer 1 (physical) and Layer 2 (Data Link) have limits on maximum frame size
* IP includes the ability to fragment IP datagrams into pieces
* The receiving device uses the reassembly function to re-create the whole IP datagram

IP Header: 
* Version - Version of IP protocol, 4/6
* Header Length - Number of 32-bit words in TCP header, minimum value of 5. Multiply by 4 to get byte count
* Total Length - Total length of IP datagram, or IP fragment if fragmented, measured in bytes
* IP Flags, x D M
> * x - 0x80 reserved (evil bit)
> * D - 0x40 Do Not Fragment
> * M - 0x20 More Fragments follow
* Fragment Offset - Fragment offset from start of IP datagram, measured in 8 byte (2 words, 64 bits) increments. If IP datagram is fragmented, fragment size (totaly length) must be a multiple of 8 bytes
* Protocol - IP protocol ID, including but not limited to 

<img width="147" height="48" alt="{1F7B7B40-298D-4BF0-93AB-AE40A6245CC4}" src="https://github.com/user-attachments/assets/42d0553e-70a8-4463-a0b3-bab02391c4f8" />

* Header Checksum - Checksum of entire IP header
* RFC 791 - complete internet protocol specification

Diagram of a IPv4 Header
<img width="693" height="555" alt="{F4278689-8F93-41DA-B494-9E72726AF4AD}" src="https://github.com/user-attachments/assets/e2e7fb74-7e3d-496c-9625-8ef7a8f39e15" />

TTL Header - Time To Live Field

Why be concerned about packets roaming forever?

Imaging a letter is send to an undefined zip code, each postal sorting facility decides to send it to their "default" next facility, looping through the system forever. the same can happen with an IP packet

Prevent packets roaming forever, TTL in IP header, value set when datagram created, 255 is the max, decreased by one as it passes every router, if it gets to zero the router discards, Discarding router may send an ICMP TTL expired to sender

### Routing

Routers are devices that transfer packets between different networks, generally serving as boundaries between the networks

IP networks use the NET ID portion of the IP address to identify the specific network

Routers inspect the layer 3 header of packets, and make decisions based on the IP address information in the packet

### Routing Tables

To determine where to send a packet, routers will consult a routing table that contains forwarding guidelines that the router should follow

Routing table entries require 4 pieces of information:
* Network Address: The address of a network
* Subnet Mask: The subnet mask for the given network
* Next Hop: The IP address of a neighboring router it should send packets within the given network to
* Interface: The router's own physical interface that it can send the packet out of to reach the next hop

Routing tables may have other data items, such as distance (in hops) and preference (if there are more than just one entries for the same route)

Note that the router does not need to know the whole path to the destination, just needs to know the next router

### Routing Tables vs Switch Tables

Switching is Layer 2
* Look at layer 2 headers and monitor mac address
* Switches keep track of MAC addresses and ports they are on
* Will forward packets to the appropriate port based on MAC

Routing is Layer 3
* Builds a table of Network IDs and the IP of the next router in that direction
*  Inspects packets for NetID of IP packets and forwards them to next router on the way

### Default Route - Gateway of Last Resort

Routers can also add a "default route" to their table, typically used by default if the destination network is not in the table

Commonly used to send all internet traffic to ISP

Routers on a network like Champlain only need to know the internal Champlain network addresses, all other network can be sent to the ISP

Not to be confused with default gateway, just a router saying if idk where the packet goes send it on the default route

### Routing Protocols

Routers use routing protocols to exchange routing information with each other, sending packets from one to another about networks and how to access them

Routers use the info to build their routing tables

#### Types of routing protocols

IGP: Interior gateway protocols refer to processes running on routers inside an organizations network
> Within an organization
>
> Carries information about internal infrastructure prefixes
>
> Widely used IGPs: RIPv2 (Routing Information Protocol) OSPF (Open Shortest Path First)

EGP: Exterior gateway protocols refer to the processes running between routers bordering directly connected ISP networks
> Used to convey routing information between organizations 
>
> De-coupled from the IGP
>
> Current widely-used EGP: BGP (Border Gateway Protocol)

Why both are needed: 

EGP: Scaling to large networks, define administrative boundaries/policies, controlling reach-ability of prefixes and connecting multiple IGPs

### Link State Routing Protocols

More scalable method for IGP - Link state routing protocols

Routers figure out who their neighbors are

After initial convergence - only send Hello's and the link state updates with changes

Uses more advanced route selection metrics like bandwidth

Open Shortest Path First (OSPF) is the most popular IGP

#### OSPF and Link State advertisements

<img width="1368" height="573" alt="image" src="https://github.com/user-attachments/assets/21e4a241-736b-49f5-8049-267055bff637" />

Adjacent routers send Hello every ten seconds (default) changes are propagated through link state advertisements (LSAs) as needed

### RIP - Routing Information Protocol

RIPv2
* Routers send out broadcasts/multicasts with their routing table 
* Other routers listen, updating tables accordingly
* Typically send out tables every 30-60 seconds

RIP is a distance vector routing protocol, meaning that routing preference is based solely on HOPS
* Pro - Very easy to configure, great for more simple/smaller networks
* Con - Noisy, lots of broadcasts, slow to converge, and does not scale to large or complex networks

<img width="904" height="566" alt="{E4C89F42-EC35-4603-A151-63B2439B3105}" src="https://github.com/user-attachments/assets/badde383-48c9-43e6-84bf-cb3e6a8f4adb" />

RIP packet

<img width="481" height="339" alt="{A6D8F5E0-76B0-4AA1-8D32-5694675E3950}" src="https://github.com/user-attachments/assets/87db56b1-40e1-4f8c-ae63-cb789bafe7ea" />

### IP Support Protocols

While IP is the primary Layer 3 protocol, some additional protocols operate within layer 3 to support IP, such as ICMP

### ICMP 

Internet Control Messaging Protocol, an IP support protocol and is designed as a health and maintenance protocol, and is not intended to carry user data, just system messages

Ping commands typically use ICMP messages

ICMP contains two message types, messages for reporting errors and messages used to obtain information

Echo Request and Echo Reply obtain information
* Used by the ping application to test connectivity
* When a host receives an echo request message ICMP software on a host or router sends an echo reply that carries the same data as the request

Errors:
* Time Exceeded and Destination Unreachable report errors when a datagram cannot be delivered successfully
* A destination is unreachable if no route exists to the address
* A datagram times out if
> * Either the TTL count in the header expires or
> * Fragments of the datagram do not arrive before the timer expires

ICMP Header:

<img width="937" height="245" alt="{243BF062-717F-439D-870E-B90FCA326AF2}" src="https://github.com/user-attachments/assets/8633704c-c5b3-4b45-b4d7-02fdc941be22" />

ICMP types and codes:

<img width="915" height="442" alt="{32E15037-B6A9-4E41-A0C9-415521885A53}" src="https://github.com/user-attachments/assets/eebe5c3c-3bb9-4d30-bd7c-2b563375e173" />

Codes elaborate on what happened in the actual packet, specific reason


