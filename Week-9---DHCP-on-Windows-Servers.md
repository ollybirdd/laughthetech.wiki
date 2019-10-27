Start by making sure that the server you are installing DHCP on is connected to your server manager and it is running. 

1. Add roles and features > Select server that will be DHCP > Server Roles > DHCP Server > Features > Remote Server Administration Tools> Role Administration Tools > DHCP Server Tools > Install

2. Add roles and features > Select server you want to manage DHCP on > Features > Remote Server Administration Tools > Role Administration Tools > DHCP Server Tools > Install

3. DHCP > DHCP Server > DHCP Manager > Server-Name > IPv4 > New Scope > Follow Wizard Steps (follow defaults, adding in the relevant IPs, including correct DNS, Gateway, and IP range) > Yes, activate now

4. Edit Workstation settings to retrieve IP through DHCP

5. You now have DHCP running on windows. 

WARNING: Do not run if you have a different DHCP server running. Nothing will work and you _will_ cry.