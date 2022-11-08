## Commands
* `Write-Host <content>` - Writes content to the terminal
* `cd <file path>` - Travel to location in file path
* `pwd` - Print current path
* `history` - Print command history
* `$<variable name> = <value or $variable>` - Declare and set a variable
* `$path.split(';')` - There are multiple ways to change this command (i.e. which variable it is called on, what character you search for) but this splits $path up into the strings separated by ';'.
* `alias <command>` - Find if a command, from Linux for example, has a windows equivalent set
* `alias | findstr <string>` - Find all alias' that have the specified string
* `Set-Alias -Name <new command alias> -value <Windows Command>` - Set a new alias for a windows command
* `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` - Allows you to execute .ps1 files as commands as the currently logged in user
* `Resolve-DnsName <name>` - Same as Linux nslookup
* `Get-ADComputer -Filter* | Select-Object Name` - Gets the names of all domain computers
* `Enter-PSSession -ComputerName <name>` - Remotes into the corresponding computer
* `Invoke-Command -ComputerName <name> -ScriptBlock { <script(s)> }` - Runs specified scripts on other computer remotely
* `New-ADUser <name>` - From an administrator instance of Powershell, this adds a new user
* `New-ADGroup -Name <name> -GroupScope <scope>` - From an administrator instance of Powershell, this adds a new group
* `Add-ADGroupMember -Identity <group name> -Members <username>` - From an administrator instance of Powershell, this adds a user to a group
* `Get-ADUser -Identity <username>` - From an administrator instance of Powershell, gets information on a user
* `Get-ADGroupMember <group name>` - From an administrator instance of Powershell, gets information on users in the specified group

## Syntax
* `param([<data type>] <identifier>)` - States that there are parameters for this script