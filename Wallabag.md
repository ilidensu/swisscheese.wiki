# Installation for Wallabag On LEMP server Ubuntu 16.04 with PHP 7

For all PHP packages can be found here: https://packagist.org/

## Pre-req

Installed LEMP and configured



### Install Composer
Update Package Manager
     $ sudo apt-get update

#### Composer PHP Dependencies
     $ sudo apt-get install curl php-cli php-mbstring git unzip

#### Installing Composer
     $ curl -s https://getcomposer.org/installer
     $ php composer-setup.php --install-dir=bin --filename=composer

### Wallabag PHP Dependencies

     $ sudo apt-get install php-session php-ctype php-dom php-hash php-simplexml php-json php-gd php-mbstring php-xml php-tidy php-iconv php-curl php-gettext php-tokenizer php-bcmath

#### Need one PDO

     $ sudo apt-get pdo_mysql

or

     $ sudo apt-get pdo_sqlite

#### get Make
     $ sudo apt-get install make

## Installation


     $ cd ~
     $ git clone https://github.com/wallabag/wallabag.git

Move the entire folder to the web server directory

     $ sudo mv -R /var/www/html/

     $ cd /var/www/html/wallabag

     $ make install

If all the configurations are set correct then it should work

Troubleshoot by checking out error messages of the installation

Change the permissions of the following folders to allow for web access

     $ sudo chown -R www-data:www-data /var/www/html/wallabag/web
     $ sudo chown -R www-data:www-data /var/www/html/wallabag/var
     $ sudo chown -R www-data:www-data /var/www/html/wallabag/bin
     $ sudo chown -R www-data:www-data /var/www/html/wallabag/app/config
     $ sudo chown -R www-data:www-data /var/www/html/wallabag/vendor
     $ sudo chown -R www-data:www-data /var/www/html/wallabag/data

### Configuration on Nginx

     $ cd /etc/nginx/sites-available
     $ sudo nano /etc/nginx/sites-available/wallabag

     server{
            listen 8000;
            server_name DomainName;
            root /var/www/html/wallabag/web;
            
            location / {
                        fastcgi_pass unix:/run/php/php7.0-fpm.sock;
                        fastcgi_split_path_info ^(.+\.php) (/.*)$;
                        include fastcgi_params;
                        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
                        fastcgi_param DOCUMENT_ROOT $realpath_root;
                        internal;
            }
            location ~ \.php$ {
                        return 404;
            }
            error_log /var/log/nginx/wallabag_error.log;
            access_log /var/log/nginx/wallabag_access.log;
     }








Finally You should be able to access Wallabag on http://Domain.or.IP.Address:8000

Troubleshoot
 - Blank page or Can't connect to page
 Check the _permissions_ of **Owner:Group** is set to **www-data:www-data** of the main files (web, var, bin, app/config, vendor, data)
 - Permissions are correct but still a blank page. 
Check if installation occurred in the /var/www/html/wallabag folder instead of local account folder. Issues is that some configuration settings occur during this time that point back to the full installation directory. Issues such as security is set and cannot be undone and requires you to activate the 'make install' again in the web folder
 - Placed nginx configuration port inside DO file instead of making one for wallabag
 - Used commands such as `netstat -plnt` to check for active connections and `ufw status verbose` to check if port is open





