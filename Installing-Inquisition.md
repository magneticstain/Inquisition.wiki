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
* Python 3.4<=
* PHP 5.4<=

### Install Required Software
To install the required software, you can follow the instructions below. These instructions should work on both Debian-based and CentOS-based OS's:

#### Third-Party Software and Interpreters
* LAMP: [Debian](https://www.howtoforge.com/tutorial/install-apache-with-php-and-mysql-lamp-on-debian-stretch/) | [CentOS w/ PHP7](https://www.cyberciti.biz/faq/how-to-install-php-7-2-on-centos-7-rhel-7/) | [CentOS w/ PHP5 \(Legacy\)](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)
* Redis: [Redis Quick Start (all OS's)](https://redis.io/topics/quickstart) | [Redis Advanced Setup Guide \(Recommended\)](https://www.tecmint.com/install-redis-server-in-centos-ubuntu-debian/)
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
user@localhost ~ $ cd Inquisition/
```

## Install Plugins
### Python
Installing the required python plugins is easy with pip:
```bash
user@localhost ~/Inquisition/ $ sudo pip3 install -r requirements.txt
```

### PHP
To install the required plugins for PHP, we can use composer:
```bash
user@localhost ~/Inquisition/ $ sudo composer install
```

## Install Application
By default, only the application files for Inquisition are installed. However, Inquisition can be installed in "standalone" mode, where the application and DBs reside on the same host.

To install in either mode, run the installation script of choice and follow the prompts:

### Default
```bash
user@localhost ~/Inquisition/ $ sudo ./install/install.sh
```

### Standalone
```bash
user@localhost ~/Inquisition/ $ sudo ./install/install.sh -S
```

This script will create all necessary directories, copy over application files, and initialize the Inquisition database. When prompted, enter the password for the root account in MySQL:
```bash
Initializing database...
Enter password: 
```

**NOTE: this script creates a service account for Inquisition both on the target system and in MySQL, both called 'inquisition'. The system account is set to not allow logins, but MySQL account is set with a blank password by default. You can follow [this guide from Oracle](https://dev.mysql.com/doc/refman/5.7/en/resetting-permissions.html) showing how to reset it to a stronger password (highly recommended).**

# Configuring the Web Server
Once the application files are in place, we're now ready to setup the web server (in this guide, we're using Apache) to serve the Web UI for Inquisition.

## Site Config
The site config for Inquisition only has one required line:
```apache
DocumentRoot /opt/inquisition/web
```

It's also recommended to keep the logs in the same directory as the application logs as well:
```apache
ErrorLog /var/log/inquisition/web-errors.
CustomLog /var/log/inquisition/web-access_log combined
```

The rest is up to you. 

### TLS
TLS is required as HSTS is enabled within Inquisition. Recommended TLS settings can be seen in the below example config. General instructions on configuring TLS in Apache can be found [on the Apache project's website](https://httpd.apache.org/docs/2.4/ssl/ssl_howto.html).

If a valid third-party certificate is needed, try (Let's Encrypt)[https://letsencrypt.org/getting-started/].

### Example Config
```apache
<IfModule mod_ssl.c>
    <VirtualHost _default_:443>
	ServerName inquisition.mycompany.com

        DocumentRoot /opt/inquisition/web

        <Directory /opt/inquisition/web/>
            Options Indexes FollowSymLinks
            AllowOverride All
            Order allow,deny
            Allow from all
            Require all granted
        </Directory>

        LogLevel notice

        ErrorLog /var/log/inquisition/web-errors.log
        CustomLog /var/log/inquisition/web-access_log combined

        SSLEngine on

        # Replace these with your own TLS certificates
        SSLCertificateFile  /etc/ssl/certs/inquisition.pem
        SSLCertificateKeyFile /etc/ssl/private/inquisition.key

        <FilesMatch "\.(php)$">
            SSLOptions +StdEnvVars
        </FilesMatch>

        BrowserMatch "MSIE [2-6]" \
            nokeepalive ssl-unclean-shutdown \
            downgrade-1.0 force-response-1.0
        # MSIE 7 and newer should be able to use keepalive
        BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown

        SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
        SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
        SSLHonorCipherOrder On
        SSLCompression off

	# compress text, html, javascript, css, xml, json:
	AddOutputFilterByType DEFLATE text/html
	AddOutputFilterByType DEFLATE text/css
	AddOutputFilterByType DEFLATE image/svg+xml
	AddOutputFilterByType DEFLATE image/png
	AddOutputFilterByType DEFLATE application/javascript
	AddOutputFilterByType DEFLATE application/x-javascript
	AddOutputFilterByType DEFLATE application/json
	AddOutputFilterByType DEFLATE application/font-sfnt
    </VirtualHost>
</IfModule>
```

## Apache Plugins
Inquisition currently requires the following Apache plugins enabled to work:
* `rewrite`
* `headers`

To enable:
```bash
user@localhost ~ $ sudo a2enmod rewrite
user@localhost ~ $ sudo a2enmod headers
```

# Conclusion
At this point, Inquisition should be installed and ready to use. See the [Getting Started](https://github.com/magneticstain/Inquisition/wiki/Getting-Started) article to find the next steps needed to fully complete the setup of your Inquisition instance. Or, view the [Inquisition User Guide](https://github.com/magneticstain/Inquisition/wiki/Inquisition-User-Guide) for operational usage, including how to run Inquisition and details about it's components.