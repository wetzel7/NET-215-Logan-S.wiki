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


