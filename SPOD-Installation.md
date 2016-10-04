# From Zero to SPOD
A full guide for SPOD installation

## SPOD Requirements
* Linux (this guided is tested on [ubuntu-14.04.5-server-amd64](http://releases.ubuntu.com/14.04.5/ubuntu-14.04.5-server-amd64.iso))

* Apache Web Server (local installation)
  * `sudo apt-get install apache2`

* Enable Apache mod-rewrite
  * `sudo a2enmod rewrite`
  * `sudo vim /etc/apache2/apache2.conf`
  * Locate the <Directory /var/www/> section and change AllowOverride value to All, the section will look like this:

        ```xml
        <Directory /var/www/>
            Options Indexes FollowSymLinks
            AllowOverride All
            Require all granted
        </Directory>
         ```
  * `sudo service apache2 restart`

* MySql Server (local or remote installation) (Take note of your root password)
  * `sudo apt-get install mysql-server`

* Install PHP and all the required PHP module
 * `sudo apt-get install php5`
 * `sudo apt-get install php5-gd`
 * `sudo apt-get install php5-mysql`
 * `sudo apt-get install php5-curl`
 * `sudo service apache2 restart`

* NPM
 * `sudo apt-get install npm`