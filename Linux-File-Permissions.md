## Overview

I created the users Alice, Bob, and Fred.  I created groups and directories for marketing and management.  I changed the directory groups to match the group they were named after.  I created newproducts.txt in /marketing and changed the user to Fred, the group the marketing, and changed the permissions so only Fred can modify the file and the marketing team can only read it.  I created bobreview.txt in /management, changed the user to Alice, changed the group to management, and changed the permissions so both could read and modify.  For /management, /marketing, and their contents, other users can not read, write, or execute.

## Commands

* `useradd <name>` - add a user with specified name
* `passwd <name>` - set password for user
* `su - <name>` - become user with <name>
* `echo <text>` - print text
   * `echo <text> > <file path>` - overwrite text to file, create file if not already created, `>`
   * `echo <text> >> <file path>` - append text to file, `>>`
* `groupadd <name>` - add a group with specified name
* `usermod -aG <group name> <username>` - add user to group
* `mkdir <file path/directory name>` - create a directory at location
* `ls <directory path>` - list directory contents, if directory path is empty, it lists contents of current directory
   * `-d` - list directories, not contents
   * `-l` - long listing format
* `chgrp <group name> <directory>` - changes group of directory to specified group so group permissions will apply to that group
* `chown <username> <directory>` - changes owner of directory to specified owner
* `chmod <u/g/o/a><+/-><r/w/x> <directory>` - adds or removes read, write, and execute privileges to specified parties
   * `u` - user, the owner
   * `g` - group, the group that is specified as part of that directory may have special privileges that others do not have
   * `o` - other, other users, anyone that is not the owner or in the group
   * `a` - all, applies changes to every party listed above
   * `*` - if `<directory>` is replaced with or contains `*` at the end, then permissions for every file in that directory will be changed
* `cat <file path>` - print contents of file

### chmod Extra Info
Permissions can be modeled with a 3 digit number with each digit being between 0 and 7.  Each number represents the read/write/execute permissions for the owner, group, and others (in that order) with the following system:

* Read = 4     ->   100   ->   r--
* Write = 2    ->   010   ->   -w-
* Execute = 1  ->   001   ->   --x

`chmod u+rwx,g+r,0-rwx filename.txt` == `chmod 740 filename.txt

User:   7 -> 111 -> rwx

Group:  4 -> 100 -> r--

Other:  0 -> 000 -> ---

## Reflection

All of this sort of clicked for me.  It's really simple when you think about it, even the way you set permissions in chmod with a three digit number.  I kind of enjoyed it because I feel like I'm finally understanding how Linux works and I understand why it's so useful.  The commands behind creating users and groups and changing owners and groups in directories is not complicated either.  It seems very useful and simple to be able to determine permissions by owner, group, and other users.