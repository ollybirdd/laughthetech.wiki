Let's start off with: use nano from putty, please, don't kill yourself using vi, you don't hate yourself that much, do you, Holly?

Next: this is ridiculously easy as long as you remember that the majority of the config file is commented out. Which means that the line you are editing is commented out. Which is why it wasn't working. 

So, to actually get to the point: securing ssh to prevent root login is literally just changing a yes to a no in the ssh_config file, found in the /etc/ssh/ directory. The line you need to change is "Permit Root Login yes". Technically, if you actually know how to close and save in vi, vi is the easier editor, but because I do not, we use sudo -i and then nano /etc/ssh/sshd_config because we're like that. 

This change creates a condition in the login parameters that requires the UID of the user to be over 1000; since root is 0, it won't allow root to login, but all other users are unaffected. 