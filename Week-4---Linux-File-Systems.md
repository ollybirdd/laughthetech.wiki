The linux file system is pretty simple once you understand the way it's set up; there is one "user" who owns the file; a group that the file is in, and then everyone else. There are two ways to understand the way that that's divided out; the nine alphabetical character way OR the octal way. The nine character method is rwxrwxrwx, with each triad of rwx relating to specific permission sets. The user, or owner, set is the first set; then the group set, then the "everyone else" set. rwx itself stands for read, write, execute, and can be represented in the binary by using three 0s or 1s. If you want someone to have only read priveleges, they would have a permission set of 100, or 4, while someone with only execute priveleges has a permission set of 001, or 1. With full permissions, a user or group will have a permission set of 111, or 7. There are 8 privelege sets, ranging from no access to full access and all of the variants inbetween. 

To edit privileges: 
1. determine who owns the file. Either be them, or be root, to change the permissions of the file or folder
2. know who needs access.
3. make a group of those people
4. chmod ugoa+permissionnumber file
5. hopefully that worked; if it didn't, just change the ownership for a quick second(chown user:class file)

Adding users:
1. useradd user
2. passwd user (enter password when prompted)
3. usermod -aG to add new groups
4. to give priveleges, add to the sudo group; this makes them able to use the sudo commands. 