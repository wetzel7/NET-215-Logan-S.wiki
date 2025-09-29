### Subnetting

Organizations are "assigned" a network address to use on the Internet
- Assignment is handled by the internet Assigned Numbers Authority (IANA)

- For Example, Champlain college uses 216.93.144.0/20 (255.255.240.0)

- This means that all champlain college IP's have to start with the same 20 bits

Champlain Network Assignment

- 216.93.144.0/20 assigned to champlain

<img width="807" height="141" alt="{BFB395C0-B933-4E2B-8596-C8C22640357F}" src="https://github.com/user-attachments/assets/8643a798-12d0-490e-a872-a802a20dae09" />

- Green is NETID, Red is Host ID

- All of our system's IP addresses have to use the same first 20 bits

- For hosts - we can use the remaining 12 bits however we want

Most Organizations need more that one "network"

As we know, there are limits to how many hosts can be on a network because too many cause broadcast issues

therefore, orgs can use some of their host bits to create new networks

<img width="1091" height="551" alt="{F3604819-494C-4FB3-947C-FFDDFF65116F}" src="https://github.com/user-attachments/assets/ef5f6de2-7216-4233-a1cd-785b3b8bb6b3" />

with /24 (255.255.255.0) as the mask, each of these are now different networks:

* 216.93.144.0/24
* 216.93.145.0/24
* 216.93.146.0/24
* ...
* 216.93.149.0/24

Rules about IP Addresses

- All 0's in the host ID refers to the network itself, cannot be assigned to a host
- All 1's in a host ID is the broadcast, cannot be assigned to a host
- All 0's or all 1's in a subnet ID is okay!