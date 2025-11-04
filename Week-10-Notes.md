### DHCP

- DHCP - used to dynamically assign IP addresses to host (includes additional network config)

- DHCP server - runs a service to assign and track IP address

- What network configuration information does a client need to communicate on the network? (IP address, subnet mask, default gateway/default router, DNS server address) 

- Are you entering that info when you connect to a cafe's wifi? (No, dhcp protocol that will assign that info)

### How does DHCP work

- DHCP client makes a call for an IP address
- Uses a connectionless service model using UDP
- Implemented with two UDP port numbers for operation (same as older BOOTP protocol)
> UDP port number 67 is the destination port of a server
>
> UDP port number 68 is used by the client
>
> Therefore UDP does not use an ephemeral port

### DHCP Operations

Two primary operation phases
- Initialization Process - The process that clients use to request recieve and confirm an Ip address assignment from a dhcp server
- Renewal Process - Once a client has an assignment (lease) it coordinates with the DHCP server to see if it can continue using the IP

#### Initialization 

DHCP initialization operations fall into 4 phases
- Discover: Client attempts to discover dhcp server
- Offer: IP lease offer from server to client
- Request: Client requests to use IP lease sent by the server
- Acknowledgement: Server sends ack to client that lease was accepted

Often abbreviated as DORA 

Why 4 Steps? 

- Multiple DHCP servers for redundancy - client could get multiple offers
- Using UDP, the request and acknowledgement confirm that the offer was recieved and accepted
- With just DO, an attacker could spoof lots of DHCP requests
> without a confirmation process, the server would assign all available IP's
>
> Meaning legitimate clients can't get IP's - aka DoS

### DHCP - Renewal and Rebinding

Renewing is the process for client to request continued use of the leased IP
> By default the renewal time value (t1) is 50 percent of the lease period
>
> the Client generates DHCPREQUEST messages as unicasts to the server that holds the lease
>
> if the server and lease are still available the server responds with DHCPACK message, which renews the lease and restarts the lease time clock

rebinding is if the client does not hear back from the original DHCP server and will broadcast a request (rebind) to see if another dhcp server will let it use the same IP
> If the server does not respond, the client continues to send requests until it reaches the rebinding time (T2)
>
> T2 defaults to 87.5 % of the lease period
>
> The client then sends DHCPREQUEST messages as broadcasts from any dhcp server

Expiration:
- If the lease time expires with no response from any dhcp server, the client's IP address is released and all clients TCP/IP stops 
- Except for the transmission of DHCPDISCOVER broadcasts which are used to request new configuration parameters from a DHCP server
<img width="581" height="433" alt="{2D6A552B-AA4B-4FD8-B8F3-5F2FB5B77F41}" src="https://github.com/user-attachments/assets/86a53e47-03a7-4a11-845f-46025a99bd1d" />


#### Breakdown of DORA: Discover
- The client has no IP address, doesnt know what network it is on
- Shout into wilderness from client
- Layer 2: 
> The client knows nothing so destination MAC is FF:FF:FF:FF:FF:FF - Global layer 2 broadcast
>
> The client uses its own MAC as the source MAC
- Layer 3: 
> The packet is sent to destination IP: 255.255.255.255 - Global layer 3 broadcast
>
> Source IP is 0.0.0.0 because the client doesnt have an IP yet

Discover packet: layer 2 - ethernet / layer 3 - IP / layer 4 - UDP / Upper - DHCP

#### Breakdown of DORA: Offer 
- The second packet in the process is sent from the server to the client
- it includes valid IP addresses in its IP header showing a packet traveling from a to b
- The client doesn't have an IP address yet so the server will first attempts to communicate with the client using its hardware address, provided by ARP
- However it will include the offered IP address as the destination in its IP header

Offer packet:

Notice:
> Layer 2 correct MACS
>
> Layer 3 IP (source is IP of DHCP server, DST is offered address)
>
> Layer 4: UDP 67 to 68
>
> DHCP (BOOTP) (includes the offer with lots of config info, IP address, mask, default router, DNS server, IP of DHCP server)

#### Breakdown of DORA: Request

- The third packet in the DHCP initialization process 
- Sent from the client back to the server
- Basically saying yes i want to use that IP address

#### Breakdown of DORA: Acknowledge

- Final step in the process
- DHCP server sends the requested IP address to the client in an acknowledge packet / and records that information in its database
- the client now has an IP address and can use it to communicate with the network

#### DHCP Header

- OpCode: Indicates whether the packet is a request or a reply
- Hardware Type: The type of hardware address
- Hardware length: Length of HW address
- Hops: used by relay agents to assist in finding a DHCP server
- Transaction ID: random number to pair requests with responses
- Seconds elapsed: seconds since the client first requested an address from the dhcp server
- Flags: types of traffic the dhcp client can accept (unicast, broadcast, so on)
- Client IP address (derived from your IP address field)
- Your IP address (IP address offered by DHCP server(becomes client IP address field value))
- Server IP address (DHCP server)
- Gateway IP Address (network default gateway)
- Client Hardware Address (mac address client)
- server host name ( the server's host name)(optional)
- Boot file (optional)(used by dhcp)
- Options (used to expand structure of the dhcp packet to give it more features
<img width="541" height="627" alt="{8C6383C5-B6B2-4FEB-B08A-41AB0DDE2849}" src="https://github.com/user-attachments/assets/b2c1d13a-d399-427c-828b-2ae38b0ca677" />


#### DHCP Options

- Option fields included in the packet, only required option in all dhcp packets is message type option (option 53)
- There are 8 message types

<img width="679" height="446" alt="{D6EAB83E-C5C2-4D62-B7E1-220770635AE5}" src="https://github.com/user-attachments/assets/ad73acdc-6938-45cd-9182-ff27352b4a8e" />

#### DHCP relay

unconfigured clients have no ip configuration, they know no subnet default router or dhcp server, all they can do is broadcast to the wild

broadcasts are layer 2 only

layer 3 devices (routers and servers) can be configured as DHCP relays (aka helpers) - pick up broadcasts and forward to DHCP servers

<img width="1039" height="503" alt="{49153412-48F2-4CC2-BD07-253871D30E4C}" src="https://github.com/user-attachments/assets/3d9430d4-06c9-4b6b-9a6b-adfb75cce63d" />

#### Layer 4 addressing - software

how can systems support multiple applications using a single IP address 
- TCP and UDP use the concepts of ports and sockets for virtual software addressing
- Ports and sockets enable many applications to function simultaneously on an IP device

#### Layer 4 process multiplexing/de-multiplexing

- this ex shows different applications communicating between a client and a server
- sent data is multiplexed (bundled) for transmission using the same IP and physical connection
- Received data is de multiplexed and passed to the appropriate application 

<img width="621" height="509" alt="{031B48DD-3E95-4A4E-8538-DA9EFA3ECEBA}" src="https://github.com/user-attachments/assets/e1e9b6e5-9028-4dd1-b307-d0cf5f36bc7a" />

#### How do systems keep track? TCP/UDP ports

- Source and destinations port numbers are included in the TCP and UDP headers
- 16 bit fields allow for 65535 possible ports
- each port within a particular IP device identifies a particular software process
- (de)multiplexing with port #'s

<img width="586" height="471" alt="{3AEE474E-1433-4A04-8CB9-4AA74441FDB0}" src="https://github.com/user-attachments/assets/8a8e2989-a6c4-4deb-b20b-7f35f96dd39a" />

#### Port # assignments

IANA manages port-number assignments to ensure universal compatibility around the global internet
- the numbers are divided into three ranges
> well known port numbers used for common applications - 0-1023
>
> registered port numbers for other applications - 1024-49151
>
> private/dynaic port numbers that can be used without iana registration - 49152-65535
- that being said - sys admins can change and configure port numbers easily

#### Ports and the client server model

- clients initiate communicating using TCP and UDP
> they need to know port number of the server process
- servers must port numbers known by their clients
> thus well-known and registered port numbers identify server processes

- Therefore clients send requests using known server port number as the dest port number ( a request to a web server with destination port 80)

<img width="530" height="208" alt="{3E9DA531-B261-4264-936B-6C034EA4A673}" src="https://github.com/user-attachments/assets/3eed88e7-40ac-4768-ba4e-e06dd2e0af77" />

#### Ephemeral ports (client ports)

- Servers respond to clients
> the client does not need a known port
>
> it can pick a random one and include it as the source port in the initial request
>
> the server will then know what port to send the response to

<img width="1302" height="287" alt="{D74A715C-5467-4550-AF53-80C0FAA15A6E}" src="https://github.com/user-attachments/assets/95efea98-bba6-4b97-b94a-ea3ce7c684b1" />

#### Sockets

Socket: the overall identifier of a TCP/IP application process on a device is the combination of its IP address and port number 
- specified using the notation <IP address>:<Port Number>
- For example if you have a website running on IP address 41.199.222.3, the socket corresponding to the HTTP server 41.199.222.3:80

#### Socket Pair 

Socket pair: each connection is uniquely identified using the combination of the client socket and server socket

Contains four elements:
1. Client IP address
2. Client Port
3. Server IP address
4. Server Port

<img width="730" height="491" alt="{D0B19991-E673-440E-8347-CECD1FDB35A0}" src="https://github.com/user-attachments/assets/10901b8c-fa1a-4b29-937c-cb4730a0ab41" />

#### What is UDP 

- When it comes to transport layer protocols, there are two options to consider
> Transmission Control Protocol (TCP): 
1. Provides ports for transport layer addressing
2. guarantees that data will arrive, arrive completely, and arrive in order
3. Handles flow control with sliding windows systems
> User Datagram Protocol (UDP):
1. Provides ports for transport layer addressing 

#### UDP Header

<img width="1332" height="544" alt="{8B361AA0-AA36-4A1F-AF0D-8104251B2A98}" src="https://github.com/user-attachments/assets/5bfc85e1-5565-42b7-9853-79fca3b69df4" />

#### Why use UDP

- UDP is designed to be simple and fast
- TCP requires more overhead
- More overhead means more complexity which means less performance

<img width="1168" height="290" alt="{8376B22D-7BB4-469E-92D8-C6CE112FABA1}" src="https://github.com/user-attachments/assets/64236cbb-5754-464a-9fde-317a918b3b3c" />

UDP is a viable option when:
- performance is more important than completeness
> streaming is a common example, humans only notice significant disruptions, retransmissions are not helpful for a prior point in the stream
- your exchanges are short and sweet
> simple request/reply exhanges, such as dhcp and DNS
- applications handes reliability elsewhere
> some modern protocols use UDP and add some TCP-like features in the application layer (7)

#### UDP vs TCP applications

- TCP apps
> Need reliability and flow control
>
> don't care about the performance loss due to overhead
>
> ex, transferring files between machines uses tcp, because the loss of any portion of the file renders the data useless

- UDP apps
> Dont really care if some data is lost, such as streaming video or media
>
> Don't require acknowledgement or flow control functionality
>
> UDP is also a good match when the application itself chooses to provide some other mechanism to make up for lack of functionality in UDP