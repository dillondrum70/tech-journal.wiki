# Overview

OSQueryis a service with both a CLI and a daemon that allows users to query and monitor data from the OS.  It does so by creating a database system which users can interact with to query for data.

# Report Video - Click to View

[![Report Video](http://img.youtube.com/vi/1Cp4DdMjHq4/0.jpg)](https://youtu.be/1Cp4DdMjHq4)

# Features

The CLI allows you to do this in one-off commands while the daemon allows you to automate the process with scheduled events that output to logs.  An example of what you could do with this tool that we'll be using throughout the setup process is to see devices that do not have associated binaries.  One reason why a device might not have binaries is to make it harder to find if it is malware.  This command was executed in the CLI.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/872af9ef-a657-411c-b6ea-9fda8ee3db02)

Another command you might use is one that prints out all of the processes that are listening on ports.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/248e2a16-c432-4048-bbbf-30ae653e5366)


### Logging Features

OSQuery is an effective intrusion detection system that allows you to set up your own scheduled security events then logs those events to a file.  There are two main types of scheduled events:

* **Differential** - Only logs data when that data changes, regardless of the interval.  The interval only controls how often we check for a change.
* **Snapshot** - Logs all data we ask for to the log file at every interval.  Less space efficient and more verbose.

# Installation Process

The installation process will be done through Rocky Linux 8 on the `web01` box.  We execute the following commands:

* `curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`
* `dnf config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`
* `dnf repolist | grep osquery` - Ensure you have to repo
* `dnf --enablerepo osquery-s3-rpm-repo install osquery -y` - Install

Use `osqueryi` to open the CLI and ensure that the installation was successful.

# Configuration

Config Path - `/etc/osquery/osquery.conf`

### Differential Config File Example

```
{
  "options": {
    "host_identifier": "hostname",
    "config_plugin": "filesystem",
    "logger_plugin": "filesystem",
    "utc": "true",
    "schedule_splay_percent": 10
  },
  "schedule": {
    "monitor_processes_without_binaries": {
      "query": "SELECT name, path, pid FROM processes WHERE on_disk = 0;",
      "interval": 10
    }
  },
    "packs": {
        "osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",
        "incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",
        "it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",
        "vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",
        "hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",
        "ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"
    }
} 
```

Here we have created a scheduled event that checks every 10 seconds to see if there are new processes that do not have associated binaries then logs them in `/var/log/osquery/osqueryd.results.log`.

The included packs will be important later for Wazuh.

### Snapshot Config File Example

```
{
  "options": {
    "host_identifier": "hostname",
    "config_plugin": "filesystem",
    "logger_plugin": "filesystem",
    "utc": "true",
    "schedule_splay_percent": 10
  },
  "schedule": {
    "monitor_processes_without_binaries": {
      "query": "SELECT name, path, pid FROM processes WHERE on_disk = 0;",
      "interval": 10,
      “removed”: false,
      “snapshot”: true
    }
  },
    "packs": {
        "osquery-monitoring": "/opt/osquery/share/osquery/packs/osquery-monitoring.conf",
        "incident-response": "/opt/osquery/share/osquery/packs/incident-response.conf",
        "it-compliance": "/opt/osquery/share/osquery/packs/it-compliance.conf",
        "vuln-management": "/opt/osquery/share/osquery/packs/vuln-management.conf",
        "hardware-monitoring": "/opt/osquery/share/osquery/packs/hardware-monitoring.conf",
        "ossec-rootkit": "/opt/osquery/share/osquery/packs/ossec-rootkit.conf"
    }
}
```

This is the config file we will move forward with for our example.  The only difference is that now we have a snapshots attribute in our scheduled event and that will print out all of the data we have asked for every time we pass the interval.  Logs will be stored in `/var/log/osquery/osqueryd.snapshots.log`.

### Note
After modifying this file, you MUST restart osqueryd to reflect the changes.

After restarting, we can check the contents of the `/var/log/osquery/osqueryd.snapshots.log` and see the events logging over time.

# Wazuh Integration

Wazuh can be configured to automate the queries to OSQuery.  This affords us a visual graph of all of our events and easy access to all of the data.

1. Start from Management > Groups tab in Wazuh.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/fb309d53-410c-4efc-b4c0-923b69ce9dce)

2. Select the group you want then select the files tab.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/8302f772-ebcf-4397-886b-a7fd5308b3c0)

3. Open Agent.conf and add the following block of text inside agent_config.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/c1807d01-ed53-492e-a0e8-a1fea5d0e7bd)

```
<wodle name = "osquery">
	<disabled>no</disabled>
	<run_daemon>yes</run_daemon>
	<bin_path>/bin/</bin_path>
	<log_path>/var/log/osquery/osqueryd.snapshots.log</log_path>
	<config_path>/etc/osquery/osquery.conf</config_path>
</wodle>
```

4. On `web01`, use `tail -f /var/ossec/logs/ossec.log` to open the wazuh logging file before going further.

5. Save the agent configuration on Wazuh and watch the ossec.log file to see it automatically restart the wazuh-agent service to reflect the config changes and start osquery logging.

6. Back on Wazuh, go to Modules > osquery.  If you do not see the option, enable it in settings.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/93560c74-9ca4-4b9a-91c9-bf82662fda31)

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/9b3023c2-7031-4829-a7d6-fd6212b85fcf)

7. Check the dashboard of osquery to see the events logged for `web01`.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/15a9a5c0-cd82-4eb4-9ff0-33e30039e417)

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/aca87009-7ee2-47f6-89ca-14e380bfb28c)

# Pros and Cons

### Pros

* OSQuery allows us to see information about each machine and configure logs for specific kinds of information
* OSQuery gives the ability to interpret the vast amount of data on a computer in specific ways to help admins find the real issues in all the noise
* Wazuh allows us to automate the process of OSQuery and replicate changes across an array of machines.
* We can see all the events generated by our custom OSQuery configurations all from one window in Wazuh giving us a powerful tool for intrusion detection.
* Another benefit is that OSQuery is simple and easy to use.  There is a lot of good documentation and support out there and setting up custom schedules is vary straightforward

### Cons

* Data storage is a concern because if you have a lot of schedules, especially if they are running very often like out ten second interval and with logging the entire set of data in a snapshot, then you will fill up your storage space quickly.
* OSQuery can not operate on its own very effectively, hence the need to integrate it with Wazuh.  This makes it not as efficient as other methods.
* You still need to parse all of the incoming traffic.  Right now, we only have one scheduled event, but what if you have 50 scheduled events running every few minutes and they each log a whole snapshot?  For example, even if you have one event that’s logging the processes running without binaries, someone or something needs to comb through those events to make sure none of them are trojan_virus.exe.  That requires extra work and probably automation to further distill the data into a smaller, digestible form.


# Commands

* `curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery` - Curl the key for OSQuery
* `dnf config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo` - Add the repo for OSQuery
* `dnf repolist | grep osquery` - Ensure you have to repo for OSQuery
* `dnf --enablerepo osquery-s3-rpm-repo install osquery -y` - Install OSQuery
* `osqueryi` - Open osquery

### File Paths

* OSQuery config Path - `/etc/osquery/osquery.conf`
* OSQuery Differential Log File - `/var/log/osquery/osqueryd.results.log`
* OSQuery Snapshot Log File - `/var/log/osquery/osqueryd.snapshots.log`
* OSQuery Error File - `/var/log/osquery/osqueryd.ERROR`

* Wazuh Agent Log File - '/var/ossec/logs/ossec.log`

# Review

OSQuery is a very powerful tool that is good to fit the needs of many networks as long as you are aware of the risks for storage space and other issues. For the size of the current ntwork and incoming traffic, OSQuery is perfect.  It would not scale very well with traffic.  Regardless of the shortcomings of OSQuery, the ability to create our own security events and query data from the OS is invaluable for security.

# References

* OSQuery Documentation: [https://osquery.readthedocs.io/en/latest/](https://osquery.readthedocs.io/en/latest/)

* Download Page: [https://osquery.io/downloads/official/5.9.1](https://osquery.io/downloads/official/5.9.1)

* Wazuh Integration Documentation: [https://documentation.wazuh.com/current/user-manual/capabilities/osquery.html](https://documentation.wazuh.com/current/user-manual/capabilities/osquery.html)