## Appache we server configuration

**Note this example is assuming you are using Debian Server**

First run ```apt update && apt upgrade -y``` 

This updates the server to the latest apt package's and upgrades current installed packages

Next create a new user, and add them to the sudoer's group so we are not using root for everything

```useradd *username*```

```passwd *username*```

```usermod -aG *username* sudo```

Now switch to your new sudo user and install apache using ```sudo apt install apache```

After this to allow the services for http and https through the firewall for use run the following:

```_firewall-cmd --permanent --zone=public --add-service=http _```

```_firewall-cmd --permanent --zone=public --add-service=https_```

Then reload your firewall with:

```_firewall-cmd --reload_```

From here drop your site pages into the /var/www/http/ directory and you may connect to the server using its hostname or its IP from anywhere on the local network