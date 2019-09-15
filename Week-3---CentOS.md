CentOS is a linux server and is mostly console-based, which means the Yogesh's four class days spent on Linux commands were quite useful! Most of the issues I came into here are misspellings; using the tab key to autocomplete is a lifesaver. Also, keeping a working list of the commands I need more often might not be a bad idea. 

Adding static IP: 

1. nmtui
2. in the GUI, select edit a connection
3. select the connection
4. change from automatic to manual IPv4 configuration
5. add the gateway and dns IP addresses
6. press ok, then back
7. from here you can also edit the hostname
8. exit the GUI
9. systemctl restart network
10. check ifconfig 

Adding users: 
1. useradd [username]
2. passwd [username] >>>> this will come up with a little dialog asking for the new password
3. usermod [username] >>>> change user permissions; -G will modify group


Things to do: 
* make that list of commands
* research the vi editor and how to use it properly
* find some more of the silly little console commands that make pictures!! (like sl)
* sudo v. su