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
