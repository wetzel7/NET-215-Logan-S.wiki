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
