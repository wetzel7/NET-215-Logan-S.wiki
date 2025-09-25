Data link layer can handle 1500 byte packets

Application layer packets can go on for a long time, gbs worth of data

header is very small in comparison to the data

headers are there to provide the amount of information required by each layer to do its job

How does the data progress through the layers

Put data into browser, hands it down into piece of software built into OS TCP IP Stack and modify the data, then send it down again to IP software 

Data link layer formats in a way that can be sent out to whatever physical layer is being used so the physical layer can "spit bits"

protocol vs reference model: 

OSI was created so that equipment could work with different network protocols and still interoperate (This is what network equipment should look like in an ideal world basically)

Encapsulation and headers

Put something into browser, when it descends layers it is encapsulated from an application packet to a tcp packet by adding a header, (app(packet)) -> (TCP(app(packet))) and so on, so then it would be (IP(TCP(App(packet))))

If checksum is wrong packet gets tossed (packetloss?)

encapsulation furtheration depends on how many layers there are

when it gets to the other end and goes up the stack rather than down the headers and trailers are stripped off progressively

Can only communicate with adjacent layers

drawbacks of using layered models, data gets bigger but the benefits outweigh this drawback

error correction - if there is an error in the data it's not sent up the stack, error checking occurs at data link and transport layers

TCP data checksum almost always passes because it passed checksum at data link layer, mostly just looking for missing data

why still use OSI for education? because networking professors are sadistic -Ginter

How to read headers correctly? hard work, diligence, googling

How many headers can one layer give to data? all layers can only give 1 header except ipv6, ipv6 headers are always the same length (40 bytes) but have the option to point to an extra header. 

layered models have been around as long as people have wanted to use packets for networks

use wireshark to analyze in a physical sense

Protocol Suites - not a lot besides TCP/IP