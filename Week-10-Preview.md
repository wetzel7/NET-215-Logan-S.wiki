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
