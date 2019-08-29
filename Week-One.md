**Tech Journal 8/29**
_This week: configuring windows 10 and OPNsense to allow for connections between LAN and WAN_

The first portion of this lab was within OPNsense; while somewhat unfamiliar, the console is really simple.
Use 1 and 2 to assign interfaces and IP addresses, while 8 will get you the shell and 7 will allow you to ping. 
Using 1, reassign em0 and em1; they're switched. Then, use 2 to assign the proper IPs- em0 as the WAN address and em1 as the LAN addresses. If these are incorrect, then nothing will work, even if your cables are right. They display every time you finish with an option on the console, so once they're set, you can check them without running ifconfig.
My biggest issue was with "cabling" within the vSphere- remember to check all of the network adapters for the proper
connections, especially on the routing devices. If both network adapters on OPNsense are connected to the WAN, then they aren't going to route the LAN. 

**To Research:**
* Default gateways
* Windows powershell commands
* vSphere settings