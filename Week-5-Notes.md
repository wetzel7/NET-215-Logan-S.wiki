### Network Addressing

Most modern networks have two types of addresses

Mac Addresses:
* Layer 2
* "burned" into the NIC
* Used by NIC to "pick up" packets addressed to it

IP Addresses:
* Layer 3 (network layer)
* 32 bit number, string of 32 1's and 0's / typically displayed as four 8-bit numbers with dots between, called dotted decimal notation, each 8-bit number called an octet
* Computer sees 10000001101010100001001011011100, we see dotted decimal 129.170.18.220
* Assigned by Network Admin
* The "street address and zipcode" that uniquely identifies a host on the network

IP Place Values:
* Learning the first 8 place values in binary can help
* Highest value in an octet is 255
* Looking at the place values, all 1's in the 8 bits is 
> 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255
* 35 in binary 00100011

### Network Addressing: IP Address

* IP addresses include both the network ID (zipcode) and Host ID (street address)
* Net ID is always at the beginning of the address
* Tricky part
> IP address is always 32 bit but
>
> Net ID can be different lengths, from 8 bits all the way to 30 bits
>
> Host ID is whatever is left over
>
> Subnet mask - defines how many bits are in the net ID

### Subnet Mask

* The subnet mask uses 1 and 0 bits to indicate that the corresponding bit of the IP address is part of either:
> * The network ID (bit set to 1) or the host ID (bit set to 0)
>
> * Since the network ID always comes first, the subnet mask will always be a series of 1's followed by a series of 0's

* Essentially a subnet mask indicates how many bits are used for the Network and how many for the Host.
> <img width="1226" height="175" alt="{21FE5067-CAA4-4257-BDA6-E1A05494DC6D}" src="https://github.com/user-attachments/assets/eee9a00a-a02e-469c-8718-53ef27cee3d9" />

Subnet masks can be displayed in two ways:

* Dotted Decimal Notation: Breaking it up to display like an IP address 11111111111111111100000000000000 -> 11111111 11111111 11000000 000000000 -> 255.255.192.0
* CIDR Notation/Prefix Mask/"Slash" Notation: Show the number of 1's 11111111111111111100000000000000 -> /18

Converting CIDR Notation to Dotted Decimal:
1. Determine which octet the transition from 1's to 0's occurs
> All octets before this will be set to 255 (all 1's)
>
> All octets after this will be set to 0 (all 0's)

<img width="651" height="525" alt="{F1E01E4B-B2B3-4CC3-A4EF-66A7A031EE1E}" src="https://github.com/user-attachments/assets/58839589-b35f-47f8-a7b8-eb893f817e89" />

2. Replace the ? with the proper mask number from this chart (below) 
Converting CID

<img width="606" height="585" alt="{D4617AE2-23B1-42B7-95B6-7D498333846C}" src="https://github.com/user-attachments/assets/c98d7aaa-338f-4aa5-add7-93b8291fd91a" />

<img width="646" height="249" alt="{AEB9FCFA-AF0B-403E-8BC8-8B271158B4C7}" src="https://github.com/user-attachments/assets/dcd700ce-f92d-43e5-b50b-f795a1fdf6d6" />

<img width="651" height="282" alt="{3F81DEF2-8133-4C00-A554-2638B915C65B}" src="https://github.com/user-attachments/assets/0d0f0871-3a0b-44e0-ae9d-81dd86ef0250" />


### Network Addressing: IP Address (3)

Example
> Binary: 10000001101010100001001011011100 
>
> Translated to dotted decimal: 129.170.18.220
> 
> Subnet mask is /24, meaning the first 24 bits are Network ID
>
> Meaning the network ID is 129.170.18 (first 24 bits) and the Host ID is 220 (last 8 bits)

