# From Zero to SPOD
A full guide for SPOD installation

## Index
* [SPOD Requirements](#requirements)
* [Install OXWALL](#install_oxwall)
* [Install DEEP](#install_deep)
* [Install SPOD](#install_spod)
* [Configure SPOD](#configure_spod)

## SPOD Requirements <a name="requirements"></a>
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

* Git shell client

* GitHub account

* Root access on local machine

## Install OXWALL <a name="install_oxwall"></a>

* Download [OXWALL](https://developers.oxwall.com/download) archive
* Unzip the archive in your Apache HTML/PHP root directory
* Create SPOD database 
 * `mysql -u root -pyour_password_here -e “CREATE DATABASE SPOD”`
* Change oxwall file user owner to www-data (or wathever is your php user)
 * `sudo chown www-data:www-data -R /var/www/html`
* Browse to http://your_machine_address/install
* Complete the Oxwall installation wizard

## Install DEEP
In your Apache HTML/PHP root directory create ad Datalet-Ecosystem-Provider directory,
`mkdir Datalet-Ecosystem-Provider` 
inside this directory:

* Clone COMPONENTS project 
 * `git clone https://github.com/routetopa/deep-components.git`
* Clone DEEP project 
 * `git clone https://github.com/routetopa/deep.git`
* Clone DEEPCLIENT project 
 * `git clone https://github.com/routetopa/deep-client.git`
* Configure DEEP project: Edit file configuration.xml in DEEP directory

   ```xml
<configuration>
    <deep_datalet_configuration>
      <components_repository_url_reference>DATALETS_REPOSITORY_URL</components_repository_url_reference>
    </deep_datalet_configuration>

    <deep_controllets_configuration>
        <components_repository_url_reference>CONTROLLETS_REPOSITORY_URL</components_repository_url_reference>
    </deep_controllets_configuration>

</configuration>
   ```

## Install SPOD
* Place in ow_plugins directory
* Clone ODE plugin
  * `git clone https://github.com/routetopa/spod-plugin-ode.git ./ode`
* Clone OPEN ID CONNECT plugin
  * `git clone https://github.com/routetopa/spod-plugin-openid.git ./openid`
* Clone MySpace plugin
  * `git clone https://github.com/routetopa/spod-plugin-myspace.git ./spodpr`
* Clone AGORA plugin
  * `git clone https://github.com/routetopa/spod-plugin-agora.git ./spodpublic`
* Clone OPEN WALL plugin 
  * `git clone https://github.com/routetopa/spod-plugin-openwall.git ./openwall`
* Clone TCHAT plugin
  * `git clone https://github.com/routetopa/spod-plugin-tchat.git ./tchat`
* Clone WIDGET plugin
  * `git clone https://github.com/routetopa/spod-plugin-widgets.git ./widgets`
* Clone Notification System plugin
  * `git clone https://github.com/routetopa/spod-plugin-notification-system.git ./notification_system`
* Clone SPOD API plugin
  * `git clone https://github.com/routetopa/spod-plugin-api.git ./spodapi`
* Clone AGORA EXPORTER plugin
  * `git clone https://github.com/routetopa/spod-plugin-agora-exporter.git ./agora_exporter`
* Clone Cocreatrion plugin
  * `git clone https://github.com/routetopa/spod-plugin-cocreation.git ./cocreation`
* Clone SPOD theme 
  * `cd /var/www/html/ow_themes`
  * `git clone https://github.com/routetopa/spod-theme-matter.git ./spod_theme_matter`

# Configure SPOD

* Set-up a cronjob that opens `http://YOUR_SITE/ow_cron/run.php
* Place in ow_plugins/notification_system/static/script directory
  * `sudo sh install_spod_notification_service.sh`
    * on menu select 1
* Place in ow_plugins/cocreation/static/script/etherpad directory
  * `sudo sh install_etherpad.sh`
    * on menu select 1
* Place in ow_plugins/cocreation/static/script/ethesheet directory
  * `sudo sh install_ethersheet.sh`
    * on menu select 1
* Reboot the machine
* Login as spodadmin/xxxxxxx
* Install the following plug-ins:
  * SPOD Open Data Enabler
  * SPOD OpenID Connect
  * SPOD Private Room
  * SPOD Public Room
  * SPOD Open Wall
  * SPOD THREADED CHAT
  * SPOD Widgets
  * SPOD Notification System
  * SPOD APIs
  * SPOD AGORA EXPORTER
  * Co-Creation Space for Knowledge and Data
* Configure SPOD Open Data Enabler
  * DEEP URL [mandatory]: URL of DEEP service
  * DEEP DATALET LIST [mandatory]: URL of DEEP datalet list service
  * DEEP CLIENT [mandatory]: URL of deepClient.js
  * POLYMER WEBCOMPONENT [mandatory]: URL of webcomponents-lite.js
  * OPEN DATA PROVIDER: Dataset provider base addresss (coma separated)
  * ORGANIZATION [only for CKAN]: Name of the selected organization
* CONFIGURE SPOD Private Room
  * COMPONENTS URL [mandatory]: URL of DEEP COMPONENTS
* SPOD Open Wall
  * Add relevant Open Data Provider URL and click on “Create cache”
* Activate SPOD Theme