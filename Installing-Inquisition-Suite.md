# Introduction
This guide will walk you through installing Inquisition on both RHEL-based and Debian-based Linux distros.

# Requirements
# Supported OS's
Inquisition is supported for use on:
* CentOS 6 <=
* Debian 7 <=
* Ubuntu 14.04<=

## Required Software
Inquisition requires the following software in order to run properly:

## Databases
* MySQL 5.4<=
* Redis (latest)

## Interpreters
* Python 3+
* PHP 5.4<=

### Plugins
* PyMySQL
* redis-py
* pygtail ( https://pypi.python.org/pypi/pygtail )

## Install Required Software
To install the required software, you can follow the instructions below. These instructions should work on both Debian-based and CentOS-based OS's:

### Third-Party Software and Interpreters
* MySQL: [Debian](https://www.linode.com/docs/databases/mysql/how-to-install-mysql-on-debian-7) | [CentOS](https://www.linode.com/docs/databases/mysql/how-to-install-mysql-on-centos-7)
* Redis: [Redis Quick Start (all OS's)](https://redis.io/topics/quickstart)
* Python 3: [Debian](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-debian-8) | [CentOS](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-centos-7)
* PHP: [Debian](http://php.net/manual/en/install.unix.debian.php) | [CentOS](http://dev.antoinesolutions.com/php)

### Plugins
#### Python
Installing the required python plugins is easy with pip:
```bash
root@localhost ~ $ pip3 install -r ~/Inquisition/requirements.txt
```

# Install Inquisition Itself
To install the Inquisition software, perform the following.

CD to the root directory for the application:
```bash
root@localhost ~ $ cd ~/Inquisition/
```

Run the installation script and follow the prompts:
```bash
root@localhost ~/Inquisition/ $ ./install/install.sh
```

This script will create all necessary directories, copy over application files, and initialize the Inquisition database. **NOTE: this script creates a service account for Inquisition in MySQL called 'inquisition' and is set with a blank password by default. You can follow [this guide here from Oracle](https://dev.mysql.com/doc/refman/5.7/en/resetting-permissions.html) showing how to reset it to a stronger password.**