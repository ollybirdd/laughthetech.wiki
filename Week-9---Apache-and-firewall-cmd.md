Apache is an http server; it's installation is simple, and it has so many possibilities. For the most basic installation:

1. yum install httpd >> this is the apache service; you may need to sudo this command if you aren't root

2. firewall-cmd --permanent --add-service=http; firewall-cmd --permanent --add-service=https >> these two commands will add the http and https protocols and ports to the firewall's allowed services. This is an IMPORTANT STEP. The server won't work if it can't send or receive traffic and requests to the website.

3. systemctl enable httpd >> enable the service

4. systemctl start httpd >> DETOUR TIME! if you are me, and cannot get apache to start, try killing the httpd service it keeps saying it can't kill using the PID. Trust me. That's probably why it can't start. If it's not that, then good luck, I can't help you. Seriously. (but once you've killed that process, try again. It should start.)

5. Now, go in and comment out all of the welcome.conf file in the conf.d folder in the httpd folder. Add a index.html file to the /var/www/html/ folder, and voila! working web server

Now you may decide to install php. Reasonable. Easy to do, fun, generally not going to kill you. Install php by installing the php package (yum install php), and then write a php script and put it in the same directory as the index.html file. Check it over. Make sure the syntax is correct. 

Open a browser on a computer in your DNS domain, and navigate to the web server. add /index.php to the end of your url, and then voila! a working php page. YOU NOW HAVE A WEBSERVER WOOO(except it doesn't have MySQL so it's kinda boring and not as vulnerable :(()



