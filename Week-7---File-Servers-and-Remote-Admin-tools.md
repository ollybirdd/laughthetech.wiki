File servers are basically a filing cabinet. This one is a Server Core, so it is super quick to run, but regardless. To use it in the domain, add it to the domain; you'll need to use sconfig to change settings without the traditional windows GUI. 

Once that's done, you can add it to the servers in the domain; you need to add File Resource Manager tools to the domain controller, which can be found under Remote Server Admin Tools. Once those have been installed, add the file resource manager role to the new file server. Once these have installed, run the following command on the file server:
netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes

Refresh the Server manager gui, and then you can access the resource management options for the file server in the server manager gui. 

Now that we've done that, we can add a share; use the File and Storage Services tab, under Shares to add one. Use the default settings EXCEPT: 
* change the server to be that of the file server
* name it (duh)

Now that the share is created, you can change the share permissions to reflect who should have access. This can be found under the permissions, under the "Share" tab. Remove everyone, and update it to have the groups/users that should have access. 

You can do something similar with a group policy: 
* Create the group policy (name it relevantly!)
* Edit it! 

* User configuration > Preferences > Windows Settings > Drive Maps > New > Mapped Drive 
* use the network path as the location, select the letter you want to use, then press apply
* switch to the common tab; select Item-level targeting, click on targeting
* new item > security group; in the group entry, select the three dots to find the group
* press ok; press apply; press ok
* you have successfully mapped a drive!
