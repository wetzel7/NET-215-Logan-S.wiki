### Protecting Against ARP Spoofing:

Layer 2 switches use a table of mac addresses to physical port mappings, also icluding features to protect against arp spoofing

Static mappings also allow an IP address to be associated to a mac address on a specific port, and the switch will not allow that mac used on other ports

### Dynamic ARP inspection:

DAI is a security feature that rejects invalid and malicious ARP packets

DAI relies on DHCP snooping on the switch, DHCP the service that dynamically assigns IP addresses to hosts

DHCP snooping listens to DHCP message exchanges and builds a database of MAC address, IP address, and physical ports

when DAI is enabled the switch drops ARP packets if the sender mac address and sender ip address do not match an entry in the snooping bindings database

### MAC Spoofing

Mac addresses are meant to be "unique" but are easily changed and rarely verified, what problems could this cause?
* Bypassing MAC based network access controls
> Switches or Wireless AP's may restrict to registered MACs only, just switch to registered MAC
* Impersonating another user/system
> * harder to trace actions back to user/system as mac is the same
* Preform DOS attacks, causing network issues and possibly preventing preventing access to systems being spoofed
* Redirect traffic, spoofing the default gateway or server can result in traffic being redirected to an attacker / hostile domain

### ARP Spoofing

* A Malicious actor sends illegitimate ARP packets over a lan, resulting in the **linking of an attackers mac address with the IP address of a legitimate computer or server on the network**
* The attacker's MAC address will receive any data that is intended for that IP address
* ARP spoofing attacks can **only occur on LAN networks** (layer 2 broadcast domains)
* ARP spoofing does **not** require the attacker to change their MAC address, they just need to convince the victim that the attacker's MAC is what they want/tied to the legitimate IP

How it works diagram:

<img width="1114" height="718" alt="image" src="https://github.com/user-attachments/assets/bf558c8d-36e6-4567-bb37-de599c65bb39" />

* If both the default gateway **and** the attacker respond to an ARP request for the gateway -- why does the victim choose the attacker's MAC?
> * Gratuitous ARP - a Gratuitous ARP is basically an ARP response that never had a request for it and is how most arp spoofing programs work
> * used legitimately if an IP or mac address changes so arp tables of other hosts can be updated 
> * Spoofing exploits that by sending out lots of Gratuitous ARP packets

Gratuitous ARP and ARP Spoofing Diagram

<img width="936" height="612" alt="image" src="https://github.com/user-attachments/assets/3ad3ee05-2b4b-4bfe-883e-5f0e5570f9fd" />

### ARP Spoofing Effects

* DOS Attacks - Use ARP spoofing to link multiple IP addresses with a single target MAC address, resulting in traffic intended for many different IP addresses to be redirected to the target's MAC address, overloading the target with traffic
* Session Hijacking - Session Hijacking attacks can use ARP spoofing systems to steal session IDs, allowing attackers to access private systems and data
* man in the middle attacks, relying on ARP spoofing to intercept and modify traffic between victims

### ARP and performance/efficiency
* Bandwidth Issues - each time a device sends an arp message it ties up the local network, ARP messages aren't large but having to send them for every hop of every IP datagram would be an unacceptable performance hit on the network

* Performance
> * Sending system has to wait for answer (slow) 
> * The ARP request message is broadcasted meaning **every device on the local network must use cpu time**
Solution: Caching
> * In addition to reducing network traffic, caching ensures that the resolution of commonly used addresses is fast
> * sending arp request for each datagram is inefficient, three frames traverse the network for each datagram (ARP request, ARP response, data datagram itself)
> * To reduce network traffic ARP software extracts and saves information from a response so it can be used for following packets, using a small table of bindings in memory (not keeping the info indefinitely)
> * ARP manages the table as a cache, oldest entry removed when it has run out of space or after an entry has not been updated for a long period of time, and ARP starts by searching the cache when attempting to bind an address

### ARP Cache 

* ARP information - kept in a memory cache on most OS's
* Available to view on windows based systems using arp -a or a utilty to view the IP and HWID
* ARP cache timeouts - Modern OS will set a random initial timeout for an arp cache entry between 15-45 seconds, if communication with the entry continues in that time the timeout can extend to a few minutes

### ARP Message Format

<img width="926" height="376" alt="image" src="https://github.com/user-attachments/assets/22a3a970-c79f-416a-bc78-12f1e46940f1" />

Hardware Address Type - 16 bit field that specifies the type of HW address being used, value is 1 if ethernet

Protocol Address Type - 16 bit field that specifies the type of protocol address being used, the value is 0x0800 for IPv4

HADDR LEN - Hardware Address Length is an 8 bit integer that specifies the size of a hardware address in bytes, mac addresses will be 6 bytes

PADDR LEN - Protocol Address Length is an 8 bit integer that specifies the size of a protocol address in bytes, IPv4 will be 4 bytes

OPERATION - 16 bit field that specifies whether the message is a request (1) or response (2)

### Need for Address Resolution

* Layer 2 addresses, such as IEEE 802 (Area Network) (family of standards for area networks) used for local transmissions between HW devices that can communicate directly, like NIC to NIC

* Layer 3 addresses, allows for indirectly connected devices (on different networks)

* When sending a request using IP, it is sent one hop at a time from one physical network to the next, at each hop actual transmissions occur at the physical and data link layers using mac addresses, the same happening at each hop until the router nearest the destination sends to the destination using its data link (mac) address

### Address Resolution Protocol 

ARP - Translating from a computer's IP address to an equivalent HW address is known as address resolution, so an IP to a MAC for example

ARP is local to a network

Basic operation of ARP involves encoding the IP address of the intended recipient in a broadcast message, sent in a local network to allow the intended recipient of an IP datagram to respond to the source with it's data link layer address, using a simple request and reply method 

### ARP Order of Request

1. ARP transaction begins when source device on IP network has an IP datagram to send

2. Decides if destination is on LAN or distant network

3. If on local, broadcast asking for MAC address of destination's IP

4. If on distant, broadcast asking for MAC address of the default gateway's IP

### ARP and Default Gateways

When a host needs to communicate with a system on a different network it needs MAC of default gateway

<img width="899" height="337" alt="image" src="https://github.com/user-attachments/assets/81822b24-8b7d-4d6b-8ac8-f41a10be3fdf" />


### Ethernet

Not a cable but a paradigm/protocol

used in topologies like bus star and star-like

Line checked if clear, if so message sent, in 2 computers send at the same time there is a collision, so back off for a random time and resend

### Protocols and Headers

What info do 2 network nodes need to communicate - Source and dest Address, what to do with data sent

What addresses are used in Ethernet headers - MAC addresses, 6 bytes of hex, first three are manufacturer address (OUI) and last three identify the device uniquely (vendor/address)

OUI - Organization Unit Identifier
> * First 24 bits of MAC address for a netowrk connected device, indicating a specific vendor for that device 
> * IEEE assigns OUIs to vendors
> * www.wireshark.org/tools/oui-lookup.html
> * Second 24 bits of MAC is the unique serial assigned to the device by manufacturer

### Ethernet Frame Format and Type Field

Frame format refers to organization of a packet

<img width="903" height="278" alt="image" src="https://github.com/user-attachments/assets/df930e07-c4ca-47f3-a904-2253e33a5945" />

Type field in an ethernet frame allows a given computer to have multiple protocols operating simultaneously

Similar to other protocol headers, type field indicates which protocol to send next - 2 byte field after dest and source mac ADDR

Common ethertype fields:

<img width="654" height="359" alt="image" src="https://github.com/user-attachments/assets/2d2b1f49-f9d8-4357-b58f-57ef1b75c476" />

### ARP Header Packet Format

<img width="373" height="370" alt="image" src="https://github.com/user-attachments/assets/4b6ca97c-1229-4b00-9e26-98f4c3924fc5" />

### Discussion Notes




