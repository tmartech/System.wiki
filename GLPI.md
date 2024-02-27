# Install GLPI on Debian 12

## Lamp Prerequisite

[GLPI Official Docs - Prerequisites](https://glpi-install.readthedocs.io/en/latest/prerequisites.html)

`sudo apt-get install apache2 php mariadb-server`

`sudo apt-get install php-xml php-common php-json php-mysql php-mbstring php-curl php-gd php-intl php-zip php-bz2 php-imap php-apcu`

If using LDAP :
`sudo apt-get install php-ldap`

## Database config

`sudo mysql_secure_installation`

Just follow the prompt.

### Switch admin user of the database.
Connect to db as root :
`sudo mysql -u root -p`

Exec command :
`CREATE DATABASE db23_glpi;
GRANT ALL PRIVILEGES ON db23_glpi.* TO glpi_adm@localhost IDENTIFIED BY "PASSWD";
FLUSH PRIVILEGES;
EXIT`

## Download and prepare GLPI install

[GLPI Github](https://github.com/glpi-project/glpi/releases/)

`cd /tmp
wget https://github.com/glpi-project/glpi/releases/download/10.0.12/glpi-10.0.12.tgz`

Extract to /var/www
`sudo tar -xzvf glpi-10.0.12.tgz -C /var/www/`

Define Apache user as owner
`sudo chown www-data /var/www/glpi/ -R`

1. Folder : /etc/glpi
`sudo mkdir /etc/glpi`
`sudo chown www-data /etc/glpi/`

Move config to folder
`sudo mv /var/www/glpi/config /etc/glpi`

2. Folder : /var/lib/glpi
`sudo mkdir /var/lib/glpi`
`sudo chown www-data /var/lib/glpi/`

Move files to folder
`sudo mv /var/www/glpi/files /var/lib/glpi`

3. Folder : /var/log/glpi
`sudo mkdir /var/log/glpi`
`sudo chown www-data /var/log/glpi`

4. Create config files
`sudo nano /var/www/glpi/inc/downstream.php`

Add code :
`<?php
define('GLPI_CONFIG_DIR', '/etc/glpi/');
if (file_exists(GLPI_CONFIG_DIR . '/local_define.php')) {
    require_once GLPI_CONFIG_DIR . '/local_define.php';
}`

`sudo nano /etc/glpi/local_define.php`

Add code :
`<?php
define('GLPI_VAR_DIR', '/var/lib/glpi/files');
define('GLPI_LOG_DIR', '/var/log/glpi');`

## Prepare Apache2 config

In my case, the file is called "glpi.local.conf" in reference to the domain name chosen to access GLPI: glpi.local.tech. The ideal is to have a domain name (even internal) to access GLPI in order to be able to position an SSL certificate subsequently.

`sudo nano /etc/apache2/sites-available/glpi.local.tech.conf`

Config :
```
<VirtualHost *:80>
    ServerName glpi.local.tech

    DocumentRoot /var/www/glpi/public

    # If you want to place GLPI in a subfolder of your site (e.g. your virtual host is serving multiple applications),
    # you can use an Alias directive. If you do this, the DocumentRoot directive MUST NOT target the GLPI directory itself.
    # Alias "/glpi" "/var/www/glpi/public"

    <Directory /var/www/glpi/public>
        Require all granted

        RewriteEngine On

        # Redirect all requests to GLPI router, unless file exists.
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>
</VirtualHost>
```

New Apache site :
`sudo a2ensite glpi.local.tech.conf`

Remove default site :
`sudo a2dissite 000-default.conf`

Activate rewrite module :
`sudo a2enmod rewrite`

Restart service :
`sudo systemctl restart apache2`

## Use PHP8.2-FPM with Apache2

Install :
`sudo apt-get install php8.2-fpm`

Load modules and restart service :
`sudo a2enmod proxy_fcgi setenvif
sudo a2enconf php8.2-fpm
sudo systemctl reload apache2`

Config :
`sudo nano /etc/php/8.2/fpm/php.ini`

Search and set "session.cookie_httponly" to "on" (F6)
Restart service : 
`sudo systemctl restart php8.2-fpm.service`

Configure virtualhost to use fpm :
`sudo nano /etc/apache2/sites-available/glpi.local.tech.conf`
Add before "</VirtualHost>" and after "</Directory>" :
`<FilesMatch \.php$>
    SetHandler "proxy:unix:/run/php/php8.2-fpm.sock|fcgi://localhost/"
</FilesMatch>`

Restart apache :
`sudo systemctl restart apache2`

## Install GLPI

Browse to the website using domain or ip.

Verify server config in step 0.

Set up DB user in step 1:
Server "localhost"
User "glpi_adm"
Pwd "MyPasswd"

Select DB in step 2 "db23_glpi"

Next ... and finish.

Connect to glpi using :
User "glpi"
Pwd "glpi"





