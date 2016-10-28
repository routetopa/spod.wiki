A full guide for SPOD installation

### Index
* [SPOD Requirements](#SPOD-requirements)
* [Install OXWALL](#install-oxwall)
* [Install DEEP](#install-deep)
* [Install SPOD](#install-spod)
* [Configure SPOD](#configure-spod)

### SPOD Requirements
* Linux (this guided is tested on [ubuntu-14.04.5-server-amd64](http://releases.ubuntu.com/14.04.5/ubuntu-14.04.5-server-amd64.iso))

* Apache Web Server (local installation)
  ```bash
  sudo apt-get install apache2
  ```
  
  * Enable Apache mod-rewrite
  ```bash
  sudo a2enmod rewrite
  sudo vim /etc/apache2/apache2.conf
  ```
    
  * Locate the `<Directory /var/www/>` section and change `AllowOverride` value to `All`, the section will look like this:
  ```xml
  <Directory /var/www/>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>
  ```
    
  * Restart Apache
  ```bash
  sudo service apache2 restart
  ```

* MySql Server (local or remote installation) (Take note of your root password)
  ```bash
  sudo apt-get install mysql-server
  ```

* PHP and all the required PHP module
  ```bash
  sudo apt-get install php5
  sudo apt-get install php5-gd
  sudo apt-get install php5-mysql
  sudo apt-get install php5-curl
  sudo service apache2 restart
  ````

* NPM
  ```bash
  sudo apt-get install npm
  ```

* Git shell client

* GitHub account

* Root access on local machine

### Install OXWALL

* Download [OXWALL](https://developers.oxwall.com/download) archive
* Unzip the archive in your Apache HTML/PHP root directory
* Create SPOD database

  ```bash
  mysql -u root -p
  create database spod;
  ```

* Change oxwall file user owner to www-data (or wathever is your php user)
  ```
  sudo chown www-data:www-data -R /var/www/html
  ```
* Browse to http://your_machine_address/INSTALL.txt
* Complete the Oxwall installation wizard

### Install DEEP
In your Apache HTML/PHP root directory create a `Datalet-Ecosystem-Provider` (you can use a different directory name) and three subdirectories `COMPONENTS`, `DEEP` and `DEEPCLIENT` than clone respectively the [components](https://github.com/routetopa/deep-components), [deep](https://github.com/routetopa/deep) and [deepclient](https://github.com/routetopa/deep-client) repositories.
```bash
mkdir Datalet-Ecosystem-Provider
cd Datalet-Ecosystem-Provider/COMPONENTS
sudo git clone https://github.com/routetopa/deep-components.git
cd ../DEEP
sudo git clone https://github.com/routetopa/deep.git
cd ../DEEPCLIENT
sudo git clone https://github.com/routetopa/deep-client.git
```
Edit `configuration.xml` in `Datalet-Ecosystem-Provider/deep` directory: 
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

### Install SPOD
Go to the Oxwall directory clone the SPOD plugins and theme repositories.
```bash
cd ow_plugins
git clone https://github.com/routetopa/spod-plugin-ode.git ode
git clone https://github.com/routetopa/spod-plugin-openid.git openid
git clone https://github.com/routetopa/spod-plugin-myspace.git spodpr
git clone https://github.com/routetopa/spod-plugin-agora.git spodpublic
git clone https://github.com/routetopa/spod-plugin-openwall.git openwall
git clone https://github.com/routetopa/spod-plugin-tchat.git tchat
git clone https://github.com/routetopa/spod-plugin-widgets.git widgets
git clone https://github.com/routetopa/spod-plugin-notification-system.git notification_system
git clone https://github.com/routetopa/spod-plugin-api.git spodapi
git clone https://github.com/routetopa/spod-plugin-agora-exporter.git agora_exporter
git clone https://github.com/routetopa/spod-plugin-cocreation.git cocreation

cd ../ow_themes
git clone https://github.com/routetopa/spod-theme-matter.git spod_theme_matter
```
### Configure SPOD

* Set-up a cronjob that opens `http://YOUR_SITE/ow_cron/run.php` every minute (use `wget`, for instance)
* Go to Oxwall directory and run:
  ```bash
  > ow_plugins/notification_system/static/scripts
  sudo sh install_spod_notification_service.sh
  # select 1 on menu
 
  
  > ow_plugins/cocreation/static/scripts/etherpad
  sudo sh install_etherpad.sh
  # select 1 on menu
  
  
  > ow_plugins/cocreation/static/scripts/ethersheet
  sudo sh install_ethersheet.sh
  # on menu select 1
  ```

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