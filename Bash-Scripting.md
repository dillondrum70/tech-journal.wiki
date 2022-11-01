## Commands

* `$PATH` - Environment variable where files are read from
* `env` - Displays environment variables
* `cd -` - Go back to last directory
* `history` - View command history
* `bash <filename>` - Since bash commands are just files, you can create your own files and run them with the bash command
* `chmod +x <file path and name>` - Adds 1, execute privileges, to file, default permission is 6, read write
* `./` - Current directory
* `ls` - List files in current directory
   * `-l` - Long, gives extra information on creation date, permissions, user, group, etc.
   * `-la` - Shows hidden files which are denoted with `.` at the beginning of their name
   * `<filename or directory>` - Can pass multiple, lists only those files or directories
* `awk -F '[:]' '{ print "group:" $1, " groupid:" $3 "members:" $4 }' /etc/group | grep wheel` - Uses AWK to find just the group, group id, and members of the wheel group and print them to the terminal, $1, $3, and $4 gets the first, third, and fourth piece of information separated by colons in /etc/group


## Bash Syntax

* `#!/bin/bash` - Instructs OS to use bash as the command interpreter
* `read <variable name>` - Read in input from user
* `<linux command>` - Runs Linux command and displays output
* `for i in $(seq <startNum> <endNum>); do; done;` - Loops code between `do;` and `done;`
* `if((<conditional>)); then; fi;` - - Runs code between `then;` and `fi;` if `<conditional>` is true
* `$1`, `$2`, etc. - Parameters, simply including them in the program allows them to be passed with the command
* `$*` - Indefinite number of parameters
