# Install Evelean Client

Connect in ssh to your machine launched with Evelean AMI, using your own key pairs or creating a new one

Remember user is **ubuntu**

Verify you configured correctly your aws security group, giving access in ssh to your IP address, as well as HTTP and HTTPS for future access to your web site

Example
images.githubusercontent.com/45268214/71189142-9dfe4100-2282-11ea-8d69-c72e300475dd.png

Example of ssh connexion request
`ssh -i "mykeypair.pem" ubuntu@ec2-15-186-149-170.eu-west-3.compute.amazonaws.com`


## Bootstrap to EVELEAN API server

_Go to the configuration directory_

`cd /var/www/configure`

_Launch the bootstrap script_

`sudo ./configure.sh`

**API URL: the api server your client shall be bootstrapped to, by default https://api3.evelean.com**

**Property Name: any given name for your site**

**Property URL: the URL of the site you intend to build with Evelean CMS (https://www.mydomain.com)**

**URL of the Dashboard: same as above (https://www.mydomain.com) **

**Property language: fr, en, it, etc. You define here the primary language of your web site. Other languages can be activated later on**

**admin_firstname = your first name**

**admin_lastname = your last name**

**admin_email = your email**

**admin_password = one password; remember you will later login to the CMS dashboard with admin/password**

## Verify the vhost configuration for https://www.mydomain.com

_vhost file is located into /etc/apache2/sites-available/_ 

_file should be named as com.mydomain.www.conf_

`vhost configuration example`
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

## Map your DNS to your web site URL (http://www.mydomain.com)

## Connect to your web site (http://www.mydomain.com)




