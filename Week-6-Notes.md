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

Subnet Table: 

<img width="1040" height="631" alt="{28C7E2FA-03E5-4285-9F3D-E699AFE01547}" src="https://github.com/user-attachments/assets/88e6e783-32ad-4c12-8d62-32edfa5b590d" />

Private ranges not routable on Internet
 - 10.0.0.0/8
 - 172.16.0.0/12
 - 192.168.0.0/16

Reserved Ranges
 - 127.0.0.0/8 Loopback
 - 169.254.0.0/16 Link-local host only
 - 224.0.0.0/4 multicast

### VLSM Tables - knowing increments

As seen with /23 there are certain patterns that can help you figure out network addresses

/23 - 3rd octet increment of 2 (always even)
/22 - 3rd octet increment of 4 (always multiple of 4)
/21 3rd octet increment of 8 (always multiple of 8)

<img width="1258" height="746" alt="{028F2788-B39D-4385-BFC0-6705762A4D24}" src="https://github.com/user-attachments/assets/3cb810de-b553-47af-8ab6-5306cc3b381c" />

Subnetting Techniques: Dividing in half method

Another technique to figure out subnets, whenever you want to divide a network in half, move the netmask right by one, resulting in each subnet having half as many possible nodes, then keeping dividing until reaching desired number

<img width="1146" height="506" alt="{F3C8DAB8-6B38-42A6-98E7-E775D84E3ED0}" src="https://github.com/user-attachments/assets/a7de995a-1afe-4794-9961-b8f420d33dfa" />

Interpreting network addresses becomes more difficult with subnetting

In traditional class C address


<img width="539" height="133" alt="{D239D998-C220-407F-AE5E-52E4CFF2671E}" src="https://github.com/user-attachments/assets/1c9e0efd-3485-4e93-91cd-d4cb69ca8818" />
<img width="569" height="137" alt="{8164E442-C8F9-471F-B84E-90F9159D57CD}" src="https://github.com/user-attachments/assets/4cc3cf58-1cec-4c9b-b879-cc7cda05daa2" />

### Classful Addressing

IPv4 was originally designed to have 5 default subnet masks/classes

<img width="1028" height="359" alt="{F58169B9-58B7-47AD-BC1E-38D03A9417DB}" src="https://github.com/user-attachments/assets/26ed3293-3010-4490-ae35-3050af5d67ff" />

<img width="1292" height="415" alt="{5060FA05-3314-45A8-90AF-1E62808E76CE}" src="https://github.com/user-attachments/assets/edb8866d-2546-4ce8-888c-a646e8f5cc54" />

### Subnet and Classless Addressing

As the internet grew the original classful addressing scheme became a limitation, such as an assigned class B address network with 2000 IP addresses, meaning 63536 addresses went unused. Only 2.1 million networks can be assigned which contributed to IPv4 address exhaustion 

Classless inter-domain routing (CIDR) was introduced b IETF in 1993 to address classful limitations 

### Classless inter-domain routing

CIDR is based on the variable-length subnet masking (VLSM) 

- allows the specification of arbitrary length subnet masks (aka prefix)
- CIDR notation - IP network addresses written with a suffix indicating the number of bits and prefix

Basically the prefix is the number of bites used for the network portion of the IP address

