# File services configuration with windows

Windows Server's can be configured as a file sharing and storage server as a role/feature.

This is a powerful tool and can be used to share data across a network, provide centralized storage for teams, and groups, and full access control through the windows AD permissions structure. These shares can also be auto mounted using Group Policy. 

The easiest way to set this up is to simply provision a folder on your server to contain the folders, and files that you want to share. Now you can create a AD Group or use single user permissions, to allow access to specific elements in the share. 

### File sharing Configuration

First create the folder you would like to share, and create any preliminary folder structure you would like to use.

Next right click the folder, click "Properties", then select the "Sharing" tab.

Next click "Advanced Sharing"

![image](https://github.com/T20A026/SYS255/assets/70958837/8a974aee-5190-4e9c-af4c-de20ae848fc5)

Then Check the "Share this folder" Box, and give the share a name:

![image](https://github.com/T20A026/SYS255/assets/70958837/46a980cd-f247-4c01-863b-6dddc762e73a)

From here you can click the "Permissions" button, where you can delegate permisisons to specific User's and Groups, as well as defining their access policies

![image](https://github.com/T20A026/SYS255/assets/70958837/467948a8-5872-40c2-b88b-e25e3e3c41e7)

Now click OK, and Ok again, and now you have a windows file share, with very simple access control, and it can be resolved Via Hostname OR IP. This share works an dis reliable, but there are more advanced options which will be discussed in the future.


