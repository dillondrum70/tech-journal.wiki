# Overview

This page covers the process for installing mod_security, a common Web Application Firewall service.  We will also cover how to test to make sure the firewall is working properly.

# Process

Start on `fw01-dillon`

1. Allow established connections on WAN-to-DMZ with `set firewall name WAN-to-DMZ rule 1 ...`:
* `action accept`
* `state established enable`

2. On DMZ-to-WAN, add a temporary rule 999 for software updates that allows traffic from web01 with `set firewall name DMZ-to-WAN rule 999 ...`:
* `action accept`
* `source address <web01 address>`

3. On `web01`, install mod_security and php:
* `sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`

4. Ensure the installation works with:
* `sudo httpd -M | grep security2` - Should mention security2
* `cat /etc/httpd/logs/error_log | grep ModSecurity` - Should show errors for ModSecurity

5. On `rw01`, ensure you can reach `web01` with `curl http://<web01 address>`.

6. On `web01`, `cd /var/www/html` and `touch shell.php` to add shell.php to your website.  Use chrome RDP into `mgmt01` and ssh into `web01` to copy [this link](https://gist.githubusercontent.com/joswr1ght/22f40787de19d80d110b37fb79ac3985/raw/50008b4501ccb7f804a61bc2e1a3d1df1cb403c4/easy-simple-php-webshell.php) from [this github repository](https://gist.github.com/joswr1ght/22f40787de19d80d110b37fb79ac3985).

7. Use `curl <raw php shell link> >> shell.php` to download the contents of the linked file into shell.php.

8. On `rw01` navigate to http://172.16.50.3/shell.php then:
* Use specific path `/sbin/ifconfig` to make sure the shell works.
* Then use `cat /etc/passwd` which should be forbidden.

9. On `web01` you can see the associated error log with `cat /etc/httpd/logs/error_log | grep ModSecurity` or grep for `/etc/passwd` similarly.

10. On `wazuh` you can see the error for a forbidden command by finding the "Web server 400 error code" security event.

# Summary



# Commands




# Reflection

