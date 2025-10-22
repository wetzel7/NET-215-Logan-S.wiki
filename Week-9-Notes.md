### IP uses "best-effort" delivery

IP is like a railroad, airplane, bus...

**Gets the data to a primary destination**

- What happens when you miss the train plane or bus?
- Do they care what happens to you once you've arrived?
- If you are traveling in a group do they do anything to ensure the group arrives intact?

- Do we know if packets ever reached dest?
- If packets arrived out of order can they be reassembled?
- What do with them once arrive
- Congestion?

### Transmission Control Protocol

TCP is a layer 4 protcol that improves on best effort when needed

- If a protocol must provide the following:
> Guarantee prompt and reliable communication
>
> Data delivered in exactly the same order it was sent
>
> No loss or duplication

- Then TCP can provide reliable transport service

### End to End service and virtual connections

TCP uses IP to carry messages

IP treats each TCP message as data to be transferred

_how tcp views the underlying internet_

<img width="944" height="409" alt="{3C676885-08C1-43A1-A154-9F940D00C3E9}" src="https://github.com/user-attachments/assets/d9bc3421-7cd4-4b21-94fa-ada9f23e65f6" />


### The service TCP provides to Applications

TCP has the following features
- Connection Orientation
> An application must first request a connection to a destination
- Point to Point communication
> Each tcp connection has exactly two endpoints
- Complete reliability
> TCP guarantees that data sent across a connection will be delivered completely and in order
- Full Duplex Communication
> Allows data to flow in either direction at the same time

### Understanding the TCP header

Source and destination port
- 16 bit numbers (0-65,535)
- Source port helps identify "application" sending the packet
- Destination port helps with identify "application" to receive packet

Sequence and Acknowledgement
- 32-bit numbers to keep track of communication
- Sequence tracking what is being sent in that direction
- Acknowledgement is tracking what has been received in that direction

TCP packet header format

<img width="546" height="319" alt="{9BA831E0-3C00-49FC-A22D-1E72A1DCC7C9}" src="https://github.com/user-attachments/assets/aec47c33-295b-4e62-b084-d1784081d801" />


### TCP Flags

The TCP flags are found in specific locations in the TCP header
- A "1" indicates that the flag is set
- A "0" means it is not set
> URG: Bit 106
>
> ACK: 107
>
> PSH: 108
>
> RST: 109
>
> SYN: 110
>
> FIN: 111

### TCP Features

TCP has many features, focusing more heavily on the more important ones:

- Connection-Oriented: Establishing connections with the 3-way handshake and session teardown
- Sequencing: Keeping track of the data order in both directions of the TCP communication
- Reliability: Acknowledging the receipt of packets, so that missing ones are detected and resent

### TCP 3-way handshake

- Reliable Connection Startup
> TCP allows two applications to reliably start communication using the 3-way handshake
- During the 3-way handshake to start a connection
> Each side sends a control message that specifies an initial buffer size (for flow control) and a sequence number
- TCP's 3-way exchange is necessary and sufficient to ensure unambiguous agreement
> Despite packet loss, duplication, delay, and replay events
- Handshake insures that TCP will not open or close a connection until both ends have agreed

#### SYN

First packet in the handshake is a synchronization segment (SYN - flag set in the TCP header)

<img width="929" height="417" alt="{46607D95-9F62-4231-B36A-EA1826CC78ED}" src="https://github.com/user-attachments/assets/360fd13a-b788-4e7a-b133-a199b10b7f3c" />

#### SYN / ACK

Second packet in the handshake is a SYN/ACK
- Acknowledges (ACK Flag) the SYN and session started from client to the server
- Sends its own SYN to start the session from server to client (Bi-directional communication)

<img width="929" height="543" alt="{8D534114-4F5E-4C9A-9FA6-24F67ACCA1AB}" src="https://github.com/user-attachments/assets/49bd4bb4-59eb-451c-bb4d-3cc4f562078c" />

#### ACK 

Third packet in the handshake is the ACK from the client back to the server that the server to client session is set up

<img width="812" height="532" alt="{EECB57D1-2E32-42F7-AC6A-D5B7987183DF}" src="https://github.com/user-attachments/assets/623978a3-22dd-4ffd-8b95-ee0c32d16346" />

### Connection establishment (Diagram)

<img width="802" height="461" alt="{8D62DD36-BEE2-4510-967E-C7B8CA6A9883}" src="https://github.com/user-attachments/assets/67fe463c-c035-4033-a3c0-857f1058a8d4" />

### Connection Termination

TCP also has a session termination process

- Graceful Connection Shutdown
> TCP insures that both sides have agreed to shut down the connection
>
> A connection that is left open can be a security risk

- TCP FIN segments to close
> FIN flag is used to close a connection
> A FIN and ACK is sent in each direction to guarantee that all data has arrived before the connection is terminated

TCP Connection Termination Diagram 

<img width="1332" height="491" alt="{8E19C364-B3FB-4274-834A-BA7703B2E64E}" src="https://github.com/user-attachments/assets/7834afdd-fee1-42d6-8374-67f0f05df3d9" />

### TCP Sequence Numbers

- TCP requires each end to generate a random 32-bit sequence number
- That becomes the initial sequence in that direction

### Why Random SEQ #'s?

- Random SEQ are used to prevent against people guessing the sequence number and stealing someone's session
- The probability of selecting a random value that matches the sequence used on a previous connection is low
- If an application attempts to establish a new TCP connection after a computer reboots
> TCP chooses a new random number
>
> So TCP avoids replay problems - sequence numbers on the new connection will differ from the sequence numbers used on the old connection

Acknowledgement number in SYN ACK is Sequence number from SYN packet (1st of 3 way) +1, telling client that has received everything up to whatever the sequence number is 

Acknowledgement number in ACK is the sequence number from SYN ACK packet +1 (once again)

<img width="330" height="59" alt="{C14E86AA-3511-4129-A60D-CF9701E6E967}" src="https://github.com/user-attachments/assets/e3e54ee3-47ee-4124-8a49-219de8eeab71" />

### TCP SEQ Numbers

- SYN, SYN/ACK, FIN, and FIN/ACK packets will always increase the sequence number by ONE
- Every time a system sends a packet with data it will increase the SEQ# by the number of BYTES it sent in the prior packet

<img width="443" height="261" alt="{B2AB0011-84D3-45B7-8062-1EA9D7C3CCEB}" src="https://github.com/user-attachments/assets/d34f7b35-e341-4655-bfbf-70e0032eff1c" />

- This is one direction communication
- Sequence Number increase is based on bytes
- Acknowledgement packets by themselves do not consume a sequence number

### SEQ and ACK Example (Diagram)

<img width="1240" height="647" alt="{5E32BD3F-5615-4E53-B18D-0DB1386F6EC5}" src="https://github.com/user-attachments/assets/369ec6ac-3881-40ec-b5bb-2002fd6b38e4" />

### Sequence #'s

To recap:
- A random starting sequence # is selected for each direction of the communication
- The sequence #'s increase from the starting number by the total # of bytes in the session so far
- Using bytes allows for the packets to be placed in the correct order when recieved

### Acknowledgement #'s

To recap:
- Acknowledgement #'s indicate what has been received so far 
- Simply, the initial SEQ# plus all of the bytes recieved
- Acknowledgements don't have to be sent for every packet received
> Like below, could receive 3 packets and then send ACK

<img width="1158" height="289" alt="{1B8C9A5A-548A-405F-A348-B9F639273C2D}" src="https://github.com/user-attachments/assets/c09b19c5-4aef-42c1-952e-88c5823501f9" />

### SEQ and ACK - Sequencing/Retransmission

A couple of additional points:
- Sequence and acknowledgement numbers can also indicate dropped or missing packets
- If a system does not receive a proper ACK# it can re-send 

### Sequence #'s in Wireshark

- Sequence #'s can be hard to read by humans

<img width="1136" height="309" alt="{E1ABDECF-9D17-469C-B55B-10C23C69296D}" src="https://github.com/user-attachments/assets/0eb076f7-77ae-4a25-9f70-ac9badb3a2d6" />

- 32-bit #'s are big in decimal!
- Wireshark includes the option to view relative sequence #'s 
> Displays initial SEQ# as 0