![Rosso Negativo](https://user-images.githubusercontent.com/45268214/71253706-ebcd8480-2328-11ea-8880-70cdfd66bb20.png)

# Introduction
_Evelean service under AWS is in final stage of testing and provisioning_

_please visit us at www.evelean.com and be the first to install your first Intelligent Content Marketing platform !_

***

# Install Evelean Client

_Connect in ssh to your machine launched with Evelean AMI, using your own key pairs or creating a new one_

_Remember user is **ubuntu**_

_Verify you configured correctly your aws **security group**, giving access in ssh to your IP address, as well as HTTP and HTTPS for future access to your web site._

_Example of ssh connexion request_

`ssh -i "mykeypair.pem" ubuntu@ec2-15-186-149-170.eu-west-3.compute.amazonaws.com`

***
## Bootstrap to EVELEAN API server

_Go to the configuration directory_

`cd /var/www/configure`

_Launch the bootstrap script_

`sudo ./configure.sh`

**API URL:** _the api server your client shall be bootstrapped to, by default https://api3.evelean.com_

**Property Name:** _any given name for your site_

**Property URL:** _the URL of the site you intend to build with Evelean CMS (https://www.mydomain.com)_

**URL of the Dashboard:** _same as above (https://www.mydomain.com)_

**Property language:** _fr, en, it, etc. You define here the primary language of your web site. Other languages can be activated later on_

**admin_firstname:**  _your first name_

**admin_lastname** = _your last name_

**admin_email:** = _your email_

**admin_password:** _one password; remember you will later login to the CMS dashboard with admin/password_

***
## Verify the vhost configuration for https://www.mydomain.com

_vhost file is located into /etc/apache2/sites-available/_ 

_file should be named as com.mydomain.www.conf_

_vhost configuration example_

`<VirtualHost *:80>`

        `ServerName www.mydomain.com`

        `Redirect / https://www.mydomain.com/`

`</VirtualHost>`

`<VirtualHost *:443>`

        `ServerName www.mydomain.com`

        `DocumentRoot /var/www/com.mydomain.www`


        `<Directory /var/www/com.mydomain.www >`

            `DirectoryIndex index.php`
            `AllowOverride All`
            `Order allow,deny`
            `Allow from all`

        `</Directory>`

        `SSLEngine on`
        `SSLCertificateFile /var/www/certificate/mydomain.com.crt`
        `SSLCertificateKeyFile /var/www/certificate/mydomain.com.key`

        `ErrorLog ${APACHE_LOG_DIR}/com.mydomain.www.error.log`
        `CustomLog ${APACHE_LOG_DIR}/com.mydomain.www.access.log combined`

        `php_value upload_max_filesize 20M`
        `php_value post_max_size 20M`
`</VirtualHost>`


_a symbolic link to this file is created into /etc/apache2/sites-enabled/_

***
## Map your DNS to your web site URL (https://www.mydomain.com)
***
## Connect to your web site (https://www.mydomain.com)

_For accessing the dashboard: https://www.mydomain.com/login_




