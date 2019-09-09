This week: _DNS, ADD_, **Wireshark**

Wireshark is a tool that looks at all of the traffic on your network and analyzes the traffic's protocols. In this excersize, we specifically looked at DNS protocols.  DNS protocols can be filtered by using the filter "dns". This filter leaves only the DNS traffic traversing your network. Each packet has several different bits of metadata, which provides a wondrous amount of information to look at. 
Packet information is divided up into various pieces, including frame, traffic records, type of traffic addressing, traffic protocol, and packet type. For DNS, most information will be found in the packet type section under queries. Here, you will find all of the information in the record connected to the query. The other sections are also quite useful, but not nearly as useful in this situation. 

TO research:
DNS class types
Filtering methods in wireshark
