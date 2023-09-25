# Overview

OSQueryis a service with both a CLI and a daemon that allows users to query and monitor data from the OS.  It does so by creating a database system which users can interact with to query for data.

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

The installation process will be done through Rocky Linux 8.  We execute the following commands:

* `curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`
* `dnf config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo`
* `dnf repolist | grep osquery` - Ensure you have to repo
* `dnf --enablerepo osquery-s3-rpm-repo install osquery -y` - Install

Use `osqueryi` to open the CLI and ensure that the installation was successful.

# Configuration

### Differential Config File Example

```
{
  "options": {
    "host_identifier": "hostname",
    "schedule_splay_percent": 10
  },
  "schedule": {
    "monitor_processes_without_binaries": {
      "query": "SELECT name, path, pid FROM processes WHERE on_disk = 0;",
      "interval": 10
    }
  }
} 
```


# Pros and Cons



# Wazuh Integration



# Commands



# Reflection

