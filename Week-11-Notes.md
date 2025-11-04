### DNS and Addressing 

- Because IPs aren't always consistent (load balancing, virtualization, other technologies meaning IPs could change often) DNS (Domain Name System) 

<img width="1199" height="454" alt="{CFF7CB66-D5DA-45FF-BA8C-1D819B7CF5C3}" src="https://github.com/user-attachments/assets/76b58649-07ef-43b8-8854-0aa2b783aeeb" />

- DNS operates over UDP
> Meets short and simple characteristics of UDP apps, and if a query is lost the client can just ask again
- DNS primarily uses UDP port 53 as the server port and an ephemeral port on the client
> TCP port 53 is sometimes used as well
- DNS is a request/Reponse protocol
> Uses a DNS ID number to match the query and responses

DNS diagram 

<img width="889" height="448" alt="{4B328BEA-B39D-496D-B5B1-9E646A10D942}" src="https://github.com/user-attachments/assets/60a58f47-f7ac-474b-857f-c9aa6988f726" />

- root DNS servers "Top" of the hierarchy
> authoritative name servers that serve the DNS root zone

- Configured as 13 named authorities, however in physical form a network of hundreds of servers

<img width="1068" height="399" alt="{25250B14-B26E-49ED-9272-10FBD3EE47B0}" src="https://github.com/user-attachments/assets/e2e83f05-8245-4e14-9dcf-be90fc85f560" />

- Top level domain servers, responsible for domains like .com, .net, .org, .gov, and so on

- Authoritative name servers
> Servers that provide the answer for a query about a specific name in the zone/domain 
>
> For example, IP addresses for google.com hosts can be answered by the authoritative name servers for the google.com domain

### DNS Header

- Identifier(ID number): associates DNS queries with responses
- Q/R: query or response
- AA: are answers from the "authoritative server" for that domain
- RD: The client would prefer recursion
- RA: The server supports recursion

<img width="691" height="413" alt="{E6F0A777-088B-4995-BCB3-504B679BB399}" src="https://github.com/user-attachments/assets/9b8f4295-9629-447b-b29a-00c28079f931" />

### DNS Caching

Just like with ARP, it would be inefficient to make systems and name servers continually ask the same question over and over 
- How often do you think champlain's DNS servers are asked to resolve google.com
- DNS records include a TTL value (in seconds)

### DNS TTL 

- TTL is the expiration date that is put on a dns record
- the TTL tells the recursive server or local resolver how long it should keep said record in its cache
> the longer the TTL the longer the resolver holds that information in its cache
>
> The shorter the TTL the shorter amount of time the resolver holds that information in its cache
- System and network admins have to strategically plan TTL's
> balance the query volume to server (longer ttl)
>
> quicker propagation if a record changes (a new IP address) (shorter ttl)

### DNS 

Authoritative name servers contain "records" for the domains they are responsible for

Resource records (RR): contain the name resolution information
- Include: 
> Name (FQDN(Fully Qualified Domain Name))
>
> Type (type of record)
>
> TTL
>
> Value (what the FQDN resolves to - either IP or other FQDN

### Some Resource Records - Types

- Type = (A (IPv4)) (AAAA (IPv6))
> Name is the hostname
>
> Value is the IP address 
>
> This type is simply a hostmane-to-IP address mapping
- Type = NS
> Name is the domain e.g. champlain.edu
>
> Value is the hostname of the authoritative name server for this domain
>
> This type is used as a routing function for queries
- Type = CNAME
> Name is the alias name, e.g. www.champlain.com
>
> Value is the canonical name, e.g. servereast.backup2.amazoneast.com
>
> This type simply provides the canonical name when requested
- Type = MX
> Name is the domain name
>
> Value is the name of the mail server associated with this domain

### DNS Resolution Techniques

DNS has two methods of resolution: 
- Iterative
- Recursive

When a client sends an iterative request to a name server:
- The server responds the name of another server that has the information

<img width="615" height="502" alt="{8A155623-52C7-4914-AD3E-59ED57D343F0}" src="https://github.com/user-attachments/assets/e5df81b7-d957-47d5-af2a-f8e1ea9de7d3" />

### Recursive resolution

A client sends a request to the server

that server then sends requests to other servers (iterative) to find the necessary records

then returns them to the client

<img width="668" height="547" alt="{611F91F9-AA34-4056-B1B7-D5B538304F14}" src="https://github.com/user-attachments/assets/9bafe2d0-718c-4ac4-9108-8c1ac2d0dad9" />

Not all servers support recursion

typically local dns servers will support recursion only for clients on it's local network
> e.g. champlain servers would only perform recursion to clients on the champlain network
for security and performance issues

### Open resolvers and amplification attacks

If a DNS server supports recursion to the outside world
- Known as Open Resolver
- Can be used in DoS attacks
- DNS uses UDP, so source address of requests can be spoofed
- The spoofed requests use victims ip
- All answers get sent to victim
- Can "amplify": small question and large answer

<img width="643" height="353" alt="{A70AAE79-7A11-4C1A-AC9E-644FC9B90C59}" src="https://github.com/user-attachments/assets/6fb6d969-0e17-4c2a-bbf7-5c88ecb3c234" />

### VLAN

A vlan is 

- A group of devices on one or more LANs that are configured to communicate as if they were attached to the same wire

- When in fact they are located on a number of different LAN segments

- Because VLANs are based on logical instead of physical connections they are extremely flexible 

VLANs define broadcast domains in a layer 2 network 
- A broadcast domain is the set of all devices that will recieve broadcast frames originating from any device within the set
- Broadcast domains are typically bounded by routers because routers do not forward broadcast frames

-Traffic cannot pass directly to another VLAN (between broadcast domains) within the switch or between two switches. To interconnect two different vlans you must use routers or layer 3 switches
- VLANs are often associated with IP subnetworks for example, all of the end stations in a particular IP subnet belong to the same VLAN. traffic between vlans must be routed

### VLAN Tagging
How do trunk ports know what VLAN a packet is for?
- In other words, how do the switches know that a packet between a 1st floor marketing PC and a 3rd floor marketing PC know they are on a the same VLAN?
- As packets are sent from one switch to another over
> A tag is added to the ethernet header with the VLAN ID
>
> or if untagged, the switches assume it is on the "Native" VLAN
>
> The native vlan is essentially a default vlan
>
> Native VLAN can be defined by admin

### IEEE 802.1Q (Dot1q) 

- Dot1q is a common VLAN taggin standard for Ethernet
- The 802.1Q header is inserted into Ethernet frame before crossing trunk ports
- 32 bit header (4 byte)
> 16 bits is the tag protocol ID
>
> Last 12 Bits is the VLAN ID number 
>
> e.g. 10 for engineering, 20 for marketing

<img width="521" height="164" alt="{8C0F49D1-9B23-4A97-B9D5-71E5D7098D0B}" src="https://github.com/user-attachments/assets/deaa6050-4508-4d14-973d-d4163de136dd" />

<img width="875" height="129" alt="{B4B14A17-4626-4275-9C63-109C98AA37E3}" src="https://github.com/user-attachments/assets/7825dfa7-d1f4-4d09-b507-3c4f9973d54e" />

### 802.1Q Format

- Tag protocol identifier (TPID)
> A 16 bit field set to a value 0x8100 in order to identify the frame as an IEEE 802.1Q-tagged frame
- Tag control information (TCI)
> a 16 bit field containing the following sub-fields:

priority code point (PCP) A 3 bit field which refers to the IEEE 802.1p class of service

drop eligible indicator (DEI) A 1 bit field. may be used to indicate frames eligible to be dropped in the presence of congestion

Vlan Identifier (VID) a 12 bit field specifying the VLAN to which frame belogs
> the hexadecimal values of 0x000 and 0xFFF are reserved
>
> all other values may be used as VLAN identifiers allowing up to 4094 vlans
>
> however many devices have limits on how many vlans they can support
>
> so any valid vlan id can be used but switch may only support 255 vlans total

### VLAN and switch interfaces

When using VLANs, switchports need to be configured for the appropriate vlan

two types of port configurations:
> access an access port is for end devices, only assigned a single vlan
>
> trunk ports carry multiple vlans and are used to connect switches, allows for the vlan to span across multiple switches (trunk ports tag the packets with the vlan id #, the vlan id #'s must be consistent across switches)

### Access and Trunk ports

- Ex. if we look at this picture the ports with the blue and red computers would be access ports these ports can only be in one vlan, and the two ports connecting the two switches are trunked, and can send packets on multiple vlans 

<img width="580" height="164" alt="{9FF7B185-0D58-4F83-A6CC-82601477B365}" src="https://github.com/user-attachments/assets/c2a7b184-3571-4b8c-8ed9-c20722745889" />
