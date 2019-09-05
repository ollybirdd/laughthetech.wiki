This week: **DNS**, ADD, Wireshark

DNS, is by definition, a method of name resolution from name to ip address. Using various types of records, one can send a request for an A record (record of the name of an IP) and use that to connect to an IP. AAAA is the IPv6 version of an A record, which is IPv4. CNAME records deal with canonical names and alias(es). PTR/Pointer records are the REVERSE of A records, and are the only reverse look up method. MX is mail exchange records and are specifically intended for the mail server within a domain. SRV are records of the location of services. WWW records are records for web servers and are meant to handle web traffic. 

Active Directory REQUIRES a DNS server. If it isn't there, the AD installation process will put one there. 

To research:

* Types and uses of records
* Standard set up of a DNS server