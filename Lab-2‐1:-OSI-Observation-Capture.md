## Lab Synopsis: 

In this lab, students will observe traffic in a simple LAN. The goal of this lab is to understand the role of MAC addresses in LAN communication, observe ARP communication, introduce basic features of Wireshark and traffic analysis. -Lab Source

***

### Lab Procedure:

#### Observe a simple capture - Ping the Default Gateway

1. Capture a ping to the default gateway, using ipconfig /all to identify the gateway through command prompt

2. Leaving cmd open, start Wireshark and start a capture of the Ethernet interface

3. Back in cmd, ping the default gateway

4. When the ping ends, go back to Wireshark and stop the capture

#### Inspecting the results

1. Click on the ICMP Ping Request packet
> * Deliverable, Source and Destination MAC addresses

2. Click on the ICMP Ping Response packet
> * Deliverable, MAC address of workstation's NIC and MAC address of the Default Gateway Router interface (NIC)

#### Observe a simple capture - Ping outside LAN  IP addresses

1. Repeat the steps of capturing a ping with Wireshark, using the IP 34.174.229.22 instead

2. Inspect request results, recording the source and destination MAC addresses
> * Deliverable, Source and Destination MAC addresses
> * Deliverable, What is the MAC address of 34.174.229.22

3. Repeat the steps of capturing a ping in Wireshark, pinging a neighbor's workstation (May fail, Capture Anyways)

4. Inspect the request results in packets
> * Deliverable, Source and Destination MAC addresses
> * Deliverable, What is the MAC address of your neighbor's PC? If the ping failed. what do you think might be the cause?

#### Review the packet headers and relate to the OSI reference model

1. Inspect an ICMP Echo (Request packet)
> The middle pane should show 4 headings
> * Frame n: General packet info
> * Ethernet: This contains the decode of the bits in the Ethernet Header (Layer 2)
> * Internet Protocol Version 4: Contains the decode of the IP v4 Header (Layer 3)
> * Internet Control Message Protocol: Contains the decode of the ICMP Header

> Deliverables 
> * Identify the field in the Ethernet header that indicates the next layer's header 
> * Identify the field in the IPv4 header that indicates the next layer's header
> * Look at the very first 6 bytes in the packet- what is the purpose/role of those bytes? (Destination MAC)
