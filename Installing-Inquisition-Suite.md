# Introduction
This guide will walk you through installing Inquisition on both RHEL-based and Debian-based Linux distros.

# Requirements
## Supported OS's
Inquisition is supported for use on:
* CentOS 6<=
* Debian 7<=
* Ubuntu 14.04<=

## Required Software
Inquisition requires the following software in order to run properly:

### Applications
* Apache 2.4<=
OR
* nginx (if preferred over Apache; this guide does not cover setup of this right now however)

### Databases
* MySQL 5.4<=
* Redis (latest)

### Interpreters
* Python 3+
* PHP 5.4<=

### Install Required Software
To install the required software, you can follow the instructions below. These instructions should work on both Debian-based and CentOS-based OS's:

#### Third-Party Software and Interpreters
* LAMP: [Debian](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-debian) | [CentOS](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)
* Redis: [Redis Quick Start (all OS's)](https://redis.io/topics/quickstart)
* Python 3: [Debian](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-debian-8) | [CentOS](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-centos-7)

## Application
To download the application files for Inquisition, download the latest release via the [Releases](https://github.com/magneticstain/Inquisition/releases) page. 

Or, you can use git to clone the latest repository, specifying the branch if needed.
```bash
git clone https://github.com/magneticstain/Inquisition.git
```

# Installing Inquisition
To install the Inquisition software, perform the following.

CD to the root directory of the application:
```bash
root@localhost ~ $ cd ~/Inquisition/
```

## Install Plugins
### Python
Installing the required python plugins is easy with pip:
```bash
root@localhost ~/Inquisition/ $ pip3 install -r requirements.txt
```

### PHP
To install the required plugins for PHP, we can use composer:
```bash
root@localhost ~/Inquisition/ $ composer install
```

## Install Application
Run the installation script and follow the prompts:
```bash
root@localhost ~/Inquisition/ $ ./install/install.sh
```

This script will create all necessary directories, copy over application files, and initialize the Inquisition database. 

**NOTE: this script creates a service account for Inquisition both on the target system and in MySQL, both called 'inquisition'. The system account is set to not allow logins, but MySQL account is set with a blank password by default. You can follow [this guide from Oracle](https://dev.mysql.com/doc/refman/5.7/en/resetting-permissions.html) showing how to reset it to a stronger password (highly recommended).**