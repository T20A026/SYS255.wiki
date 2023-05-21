# Active Directory

Active directory is an invaluable tool used by system administrators around the world. It allows easy access, and complete security and configuration control off user's and computers in the network. It acts as a remote administration tool, an authentication server for local SSO, and as a DNS service for the devices attached to it. 

This does come with its weaknesses as this is a central control point that can be exploited by an attacker, and be used for complete control of every User account, PC, and server joined to the AD network for administration. 

Example of the AD Management screen:

![image](https://github.com/T20A026/SYS255/assets/70958837/7c85c020-4ec9-4341-a1b3-e89e002c9f56)

### Quick Setup Guide for AD on windows server 

**Note: This was configured on windows server 2019**

Open Server Manager and click Roles Summary > Add roles and features.

Click Next.

Select Remote Desktop Services installation if you’re deploying a domain controller in a virtual machine or select role-based or feature-based 
installation.

Select a server from the server pool.

Select Active Directory Domain Services from the list and click Next.

Leave the Features checked by default and press Next.

Click Restart the destination server automatically if required and click Install. Close the window once the installation is complete.

Once the ADDS role has been installed a notification will display next to the Manage menu. Press Promote this server into a domain controller.

Now click Add a new forest and enter a Root domain name. Press Next.

Select the Domain functional level you desire and enter a password into the Type the Directory Services Restore Mode (DSRM password) section. Click Next.

When the DNS Options page displays click Next again.

Enter a domain in the NetBios Domain name box (preferably the same as the root domain name). Press Next.

Select a folder to store your database and log files. Click Next.

Press Install to finish. Your system will now reboot.


