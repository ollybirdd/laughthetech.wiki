Joining Linux to ADDS just means that you need to add some fun new packages to the linux box and then type some commands, so here we go: 

1. sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd  >> this installs all of the packages onto the server; realmd is the one responsible for handling the actual domain join, the others are just necessary for the join to go smoothly

2. timedatectl - check to make sure the timezones match; if they don't, you might run into issues. Thankfullt, my timezones matched (although the times didn't? that was kind of weird, but the timezones matched and that's the important part). 

3. realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local >> this joins the domain; if you aren't root or in sudo -i, you need to prefix the command with sudo. You will also need to type in your domain password once you've started the process

4. realm list >> this command lists out all of the details about the realm/domain(s) that the computer is connected to. 

5. logins: 
* all logins for domain users must have follow the following format:  domain-username@domain-name.local 
* if it doesn't follow the format, it will assume you're logging in as a local user, and the user may not exist in the local system. 

6. notes about sudo users: domain admins do not automatically get added to the sudo user group

