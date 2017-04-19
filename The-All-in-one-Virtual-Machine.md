> # How to download
>
> The *All in one Virtual Machine* is updated very often and it is a very large file.
> In order to request the latest download link, please send email to **coordinator@routetopa.eu**

Once you have downloaded the All-in-one Virtual Machine containing SPOD, TET and Wordpress, you can follow these instructions to customize it.

1. Update CKAN's redirect on Homepage

    ```bash
    . /usr/lib/ckan/default/bin/activate
    cd ~/ckanext-rtpa_theme
    sudo nano ckanext/rtpa_theme/plugin.py
    # Update second parameter of map.redirect()
    python setup.py install
    deactivate
    ```

1. Update CKAN's URL

    ```bash
    sudo nano /etc/ckan/default/production.ini
    # Update ckan.site_url
    ```

1. Restart CKAN

    ```bash
    sudo service apache2 restart
    ```

1. Update TET's URL

    ```bash
    . ~/venv/bin/activate
    cd venv/tet/tet/
    sudo nano tet/settings.py
    # Update CKAN_URL
    # Update SPOD_URL
    python manage.py runserver 0.0.0.0:8000 &
    deactivate
    ```

1. Update SPOD's URL

    ```bash
    sudo nano /var/www/spod/spod/ow_includes/config.php
    # Update OW_URL_HOME
    ```

1. Update DEEP's URL

    ```bash
    sudo nano /var/www/spod/spod/deep/deep/configuration.xml
    # Update deep_datalet_configuration.components_repository_url_reference
    # Update deep_controllets_configuration.components_repository_url_reference
    ```

1. Update OpenID's URL

    ```bash
    sudo nano /var/www/openid/openid/config.prod.php
    # Update server_url
    # Update trusted_roots
    # Update login_urls
    ```

1. Update OpenID_Connect's preferences
    ```bash
    mysql -uroot -p spod -e "update ow_base_preference set defaultValue = 'http://<YOUR_URL>/openid/index.php' where \`key\` = 'openidconnect_provider_url';"
    mysql -uroot -p spod -e "update ow_base_preference set defaultValue = 'http://<YOUR_URL>/openid/index.php/logout' where \`key\` =  'openidconnect_logout_url';"
    ```

1. Update Wordpress' URL
    ```bash
    mysql -uroot -p wordpress -e "update njf_options set option_value= 'http://<YOUR_URL>/site' where option_name = 'siteurl';"
    ```