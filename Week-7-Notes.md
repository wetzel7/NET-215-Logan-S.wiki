### Why IPv6

32 Bit addresses currently offered by IPv4 does not scale to the current size of the internet

More features within v6
- Mechanism for carrying real-time traffic to avoid route changes
- Ability to work with multiple peer servers
- Provide capability for using shared resources 

Why v6
- IPv5/ST was developed as a streaming protocol
- Addresses still only 32 bit and did not fix address exhaustion
- Was abandoned before ever becoming a standard

### IPv6 Features

- Retains many features from IPv4's successful design such as being connectionless (not bound to a route) and similar to IPv4 headers in datagrams containing a maximum number of hops the datagram can take before being discarded

- Despite retaining basic concepts from the current version IPv6 changes the details

- Address size increased, 128 bits as opposed to 32 bits which is a resulting address space large enough to accommodate more growth for the internet 
- Header format completely different, almost all fields changed and some replaced
- Extension headers
> - IPv4 attempted to include fields in headers to handle specific issues that might occur in internet traffic
> - IPv6 uses a standard header and deals with optional IP protocol data traffic via extension headers

### IPv4 and IPv6 Packet Comparison

<img width="743" height="497" alt="{5601AE95-7090-4ED9-BCE4-01A00B1A19D5}" src="https://github.com/user-attachments/assets/f0b7cf2c-2cc0-4026-8760-979539ae4a4e" />

<img width="700" height="364" alt="{05000A3B-2C68-40E8-85AE-1CCD12FEAE7A}" src="https://github.com/user-attachments/assets/ed92f09f-74de-4eba-a888-34cfb40df8f3" />

Although twice as large as an IPv4 header (40 bytes) IPv6 base headers contain fewer fields

### IPv6 Base Header Format

The base header format contains the following fields, in addition to source and destination addresses
- VERS (Version 6)
- TRAFFIC CLASS
> - Specifies the traffic class using a definition of traffic types
> - Known as differentiated services that a packet might need
> - Ex, to send interactive traffic (keystrokes/mouse)
> - one might specify a class that has a low latency
> - To send real time audio across the internet (sender may request path with low jitter)
- PAYLOAD LENGTH
> - corresponds to IPv4's packet length field
- HOP LIMIT
> - corresponds to IPv4 TTL field
- Field FLOW label
> - intended to associate a datagram with a particular path
- NEXT HEADER
> - used to specify the type of information that follows the current header
> - If the datagram **includes an extension header** - NEXT HEADER field specifies the type of the extension header
> - If **no extension header** exists - **NEXT HEADER field specifies the Next Protocol** (e.g. ICMP, TP, UDP)

### IPv6 Packet Formats

- IPv6 packets
> - Consist of a fixed, constant format 40-byte Base header, optional extension headers, and payload (all encapsulated within a data link layer frame)

- IPv6 header
> - Using the fixed-size 40-byte base is designed to **reduce processing time** at the destination and on intervening routers

<img width="752" height="498" alt="{E135F0C2-A210-4A84-8812-9E9947F548B3}" src="https://github.com/user-attachments/assets/a25edce1-6190-47c8-a961-f184b02d21ae" />

### IPv6 Colon Hexadecimal Notation

- IPv6 Address occupies 128 bits
- Consider a 128 bit number in the dotted decimal notation
> 105.220.136.100.255.255.255.255.0.0.18.128.140.10.255.255
- Designers of IPv6 chose a more compact notation (colon hexadecimal notation)
> - abbreviated usually as colon hex
> - each group of 16 bits is written in hex with a colon separating groups
- When the above number is written in colon hex:
> 69DC:8864:FFFF:FFFF:0:1280:8C0A:FFFF

### IPv6 Address / IPv6 Addresses

3ffe:1900:4545:3:200:f8ff:fe21:67cf
- Colons separate 16-bit fields (2 bytes, 4 hex digits)
- **Leading zeros can be ommitted** in each field as can be seen above where the field :0003: is written as :3:

In addition, a **double colon (::) can be used once in an address to replace multiple fields of zeros** known as zero compression

Example:
> fe80:0:0:0:200:f8ff:fe21:67cf
>
> can be written
>
> fe80::200:f8ff:fe21:67cf

- IPv6 addresses are typically composed of two logical parts:
> - a 64-bit network prefix used for **routing** (think Net ID)
> - - 48 bits for the routing prefix assigned to an org
> - - 16 bits for subnetting, internal routing for orgs
> - and a 64 bit interface identifier used to ID a host (think host ID)

<img width="1050" height="100" alt="{00CF78A5-E054-4B7E-9177-D148D4954D57}" src="https://github.com/user-attachments/assets/82838f2a-143f-4095-aa8d-0bab59de20e2" />

### IPv6 Subnetting

- 16 bits for subnet ID is equivilent to IPv4's class B network
> Therefore an organization can have over 65 thousand subnets (more than enough)
- Recommended that 64 bits should always be used for hosts addresses because auto configuration (to be discussed) requires 64 bits
- IPv6 subnetting works on the same concept as Variable Length Subnet Masking in IPv4

### IPv6 Netmask

- So what do netmasks look like in IPv6
> if we did equivalent to dotted decimal netmasks
>
> ffff:ffff:ffff:ffff:0000:0000:0000:0000

- CIDR notation is more effective particularly since there are no real boundaries
> - 1090::9:900:210D:325F/60 - 60 bits for network address, 68 for host
> - fe80:0:0:0:200:f8ff:fe21:67cf/24 - 24 bits for network address, 104 for host

### Example Network

- Champlain College assigned the prefix:
- 2620:E4:C000/48

- Can create subnets: where green is subnet and blue is host

<img width="517" height="156" alt="{1F2B104D-9BA1-4A1E-AF20-228C6D5ECE3C}" src="https://github.com/user-attachments/assets/39b01ac3-c244-4072-a0e6-4f11f008271d" />

###SLAAC Stateless Address Autoconfiguration

- Technology in IPv6 that allows hosts to assign a host id (the second 64 bits of its address) **without reliance on a full DHCP server**

- Basically - gets the network prefix from the local router
> Uses router advertisements to find the prefix (net id)
>
> Host then generates its 64 bit ID:
> - Often from its MAC address - but also
> - Embed IPv4 address
> - Random (to address privacy concerns)

### Use of MAC address in IPv6 Address

- MAC addresses are unique
> What is the size of a MAC address?
>
> A3:21:33:b2:11:03
>
> what if we could add a network and Subnet ID in front

### EUI-64 Format - MAC address in IPv6

- 64 bit unique identifier for each interface
- Ethernet uses MAC address:
> - 1st 24 bits - manufacturer 2nd 24 bits - unique identifier
- **IPv6 adds FFFE in between to bump to 64**
- MAC address: 00-21-9b-41-6B-D5
- IPv6 address NET_SUB_64_bits:0021:9bff:fe41:6bd5

<img width="661" height="201" alt="{FFD4DA4A-93DA-4E7B-98C9-3C447D198338}" src="https://github.com/user-attachments/assets/f03497cb-41a9-42e6-ad71-f0f3e8e84dc0" />

### IPv6 and v4 other differences

- IPv6 does not use Layer 3 Broadcasts
> No special address designated for network broadcast (aka all 1's in host ID for IPv4 - like 192.168.1.255)
>
> Impacts services like DHCP which rely on broadcasts in IPv4 are impacted by this

- No ARP: neighbor discovery and router advertisements/solicitations used instead, required ICMPv6 and Link Local Addresses
- ICMPv6
> Recall