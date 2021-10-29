First connect the device to the network and configure as need and defined before
Next add a user to the sudoers for normal use
After this to allow the services for http and https through the firewall for use run the following:
_firewall-cmd --permanent --zone=public --add-service=http _ and
_firewall-cmd --permanent --zone=public --add-service=https_
_firewall-cmd --reload_
From here drop your site pages into the /var/www/http/ directory and you may connect to the server using its hostname or its IP