First you must go the the server you wish to install the DHCP role too. In out case this was the FS01 server. While that is installing after adding the role, if you are installing on a server not the one you are currently accessing, you need to add the Remote management tools package for DHCP on the control server. Next follow the prompts to configure the DHCP server settings adding a start and end range for the client IP's and then configuring the DNS server as our DNS, or as a loopback if this service is getting installed on the DNS server. Also configure the firewall as the gateway address. Finally enable DHCP on the workstation and then release and renew to grab a fresh lease from the DHCP server.

# Installing DHCP services on a windows server

## Before Installation
Installing DHCP on windows server should usually be done on windows server core to conserve resource's, or on a Linux server/VM but if you ware working with a smaller budget, and only have access to a single windows server, I.E. your domain controller, then this is a great use case for a SOHO network setup. 

In order to administrate the DHCP server you will need to either locally install window's RSAT remote management tools, or you will need to install it on a management system.

Windows Remote management tools can be installed from Microsoft as a .msi file, which includes all of the Windows Remote Management Suite:
[Get them here](microsoft.com/en-us/download/details.aspx?id=45520)

## Installing 

Microsoft has very good comprehensive installation documentation for DHCP services on windows server
[You can find them here](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/install-configure-dhcp-server-workgroup)