To prevent root file changes from an SSH session you must edit the configuration file:

To do this you must edit "/etc/ssh/sshd_conf" and change the line "permit root access"
This makes any user below User ID number 1000 not able to run commands via SSH