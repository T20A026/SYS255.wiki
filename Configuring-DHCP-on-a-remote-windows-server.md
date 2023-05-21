# Installing DHCP services on a windows server

## Before Installation
Installing DHCP on windows server should usually be done on windows server core to conserve resource's, or on a Linux server/VM but if you ware working with a smaller budget, and only have access to a single windows server, I.E. your domain controller, then this is a great use case for a SOHO network setup. 

In order to administrate the DHCP server you will need to either locally install window's RSAT remote management tools, or you will need to install it on a management system.

Windows Remote management tools can be installed from Microsoft as a .msi file, which includes all of the Windows Remote Management Suite:
[Get them here](microsoft.com/en-us/download/details.aspx?id=45520)

## Installing 

Microsoft has very good comprehensive installation documentation for DHCP services on windows server
[You can find them here](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/install-configure-dhcp-server-workgroup)

DHCP helper configurations vary between network switching vendors, and will be required for use across multiple subnets