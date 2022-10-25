## Overview
I started a new web server, added httpd and php, then created a simple webpage with a little bit of php.  I had to allow http and https through the firewall in order to allow the workstation to access the website.

![Network (10)](https://user-images.githubusercontent.com/70776550/197861109-d1150ffc-0271-444f-aaf0-ef6a9db0d0be.png)

## Process

1. Boot up and set up the new linux box.

2. SSH from ad02 to web01 and install httpd

3. Allow https and http through the firewall with `firewall-cmd --add-service=<name> --permanent`

4. Check that everything is working on wks02 by going to the website.

5. Remove the welcome page with `rm /etc/httpd/conf.d/welcome.conf`

5. Create a new file with `nano /var/www/html/index.html` and leave a message there for testing

6. Install php with `sudo yum install php` and restart httpd

7. Create a new index.php file in the same location as index.html and give it a simple script

## Summary

1. Set up the new box and SSH into it

2. Allow http and https through the firewall

3. Remove the welcome page and put in your own index.html page

4. Install php and restart httpd

5. Add an index.php page

6. Test to ensure everything shows up

## Commands and Code
**Linux**
* `firewall-cmd --add-service=<name> --permanent` - permanently allows a service through the firewall
* `/etc/httpd/conf.d/welcome.conf` - path to default Apache page
* `/var/www/html/` - path to the location where webpages should be stored

**PHP**
* For Loop - Similar syntax to c++ for loop
* Variable Declaration - Variables don't seem to be "declared" in the traditional sense
* `$` - Preface all variables with this symbol
* `</br>` - Endline
* String-Variable Concatenation - As long as a variable is prefaced with $, then its value will be printed so `"Number: $x"` would print the value stored by x

## Reflection
I have recently gotten into web programming for my own portfolio website so getting a quick introduction to PHP was interesting for me.  Knowing how to run a web server could also be potentially useful.  I'm sure there are a lot of applications for PHP in web development.  I have never run a web server in this sense so it was new for me.  I am excited to see if we will delve more into PHP at all.