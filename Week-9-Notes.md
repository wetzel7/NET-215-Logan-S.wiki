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