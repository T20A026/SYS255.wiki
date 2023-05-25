Creating users and groups is an important part of Linux file permissions:
1. To create a new user use the command ```useradd _USERNAME_```

2. To set this new users password use the command "passwd _USERNAME_", it will prompt you to set a password with a dictionary check
3. The "ls" command lists directories below the one you are in, and can be used with arguments -l and -ls to see file permissions
4. "chmod" is used to edit file permissions and there read and write permissions. This is also used to adjust user access. 
5. "chown" is how to change a files ownership to a different user

### Making Linux user's

To Create a user use the ```useradd **USERNAME**``` command in the shown syntax. 

Then Make a new home directory for this user, usually formatted ```/home/**USERNAME**```

Next assign the user the home directory with ```useradd -m -d /home/**USERNAME** **USERNAME**```

Now add a new password to the user with ```passwd **USERNAME**```


### Chmod

To edit the file permissions of a directory or file the ```chmod``` command is used in conjunction with either a letter or number value

The Number codes for the ```chmod``` command are as following:

Owner (you)
Group (a group of other users that you set up)
World (anyone else browsing around on the file system)
Each digit of this code sets permissions for one of these groups as follows. Read is 4. Write is 2. Execute is 1.

The sums of these numbers give combinations of these permissions:

0 = no permissions whatsoever; this person cannot read, write, or execute the file

1 = execute only

2 = write only

3 = write and execute (1+2)

4 = read only

5 = read and execute (4+1)

6 = read and write (4+2)

7 = read and write and execute (4+2+1)

### Chown

The ```chown``` command is another way of setting permissions for files, and directories but by a user or group basis, usually to set file ownership.

A quick example of setting a files user owner is ```chown **USERNAME**:**USERNAME**```



