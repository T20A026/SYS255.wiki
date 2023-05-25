## Joining linux systems, to a windows domain

### CentOS 7

First you must install libraries and requirements.

```sudo yum install realmd samba samba-common oddjob```

Then you use oddjob to create a new home directory for the samba user

```oddjob-mkhomedir sssd``` 

After this completes run: ```realm join --user=_your-domain-admin-username@yourdomain.local yourdomain.local_``` with the correct credentials to join the "Realm" (domain). Now you can authenticate with AD users 

### Debian

First install requirments:

```apt-get install realmd -y```
```apt-get install ntp adcli ssd -y```

Then Create a Home directory for the samba user

```mkdir -p /var/lib/samba/private```

Then Enable the sssd 

```systemctl enable sssd```

After this completes run: ```realm join --user=_your-domain-admin-username@yourdomain.local yourdomain.local_``` with the correct credentials to join the "Realm" (domain). Now you can authenticate with AD users 



