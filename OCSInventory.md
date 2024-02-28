# OCS Inventory and GLPI

## Database

Connect to db as root : `sudo mysql -u root -p`

`
CREATE DATABASE db23_ocs; 
GRANT ALL PRIVILEGES ON db23_ocs.* TO ocs_adm@localhost IDENTIFIED BY "PASSWD"; 
FLUSH PRIVILEGES; 
EXIT
`

## Install OCS

### Prerequisites

`
apt-get -y install apache2-dev php-soap
`

`
cpan install –force CPAN
`
`
cpan install YAML
`

`
cpan install Mojolicious::Lite Switch Plack::Handler XML::Simple Compress::Zlib DBI DBD::mysql Apache::DBI Net::IP Archive::Zip XML::Entities
`

`
apt-get -y install libxml-simple-perl libdbi-perl libdbd-mysql-perl libapache-dbi-perl libnet-ip-perl libsoap-lite-perl libarchive-zip-perl make build-essential
`

`
cpan install Apache2::SOAP
`

### OCS

`
cd /tmp
wget https://github.com/OCSInventory-NG/OCSInventory-ocsreports/releases/download/2.12.1/OCSNG_UNIX_SERVER-2.12.1.tar.gz
`

`
tar xzvf OCSNG_UNIX_SERVER-2.12.1.tar.gz
`

`
cd OCSNG_UNIX_SERVER-2.12.1/
sh setup.sh
`
Follow prompt

Reload apache service :
`
systemctl restart apache2

### Config OCS DB

`
nano /etc/apache2/conf-available/z-ocsinventory-server.conf
`
Modify following line
`
PerlSetEnv OCS_DB_NAME db23_ocs
PerlSetEnv OCS_DB_LOCAL db23_ocs
PerlSetEnv OCS_DB_USER ocs_adm
PerlSetVar OCS_DB_PWD PASSWD
`

`
nano /etc/apache2/conf-available/zz-ocsinventory-restapi.conf
`
Modify following line
`
$ENV{OCS_DB_LOCAL} = 'db23_ocs';
$ENV{OCS_DB_USER} = 'ocs_adm';
$ENV{OCS_DB_PWD} = 'PASSWD';
`

Modify permissions
`
chown www-data /var/lib/ocsinventory-reports
chmod 755 /var/lib/ocsinventory-reports
`

Load Apache modules
`
a2enconf z-ocsinventory-server
a2enconf ocsinventory-reports
a2enconf zz-ocsinventory-restapi
`

Reload apache daemon
`
systemctl restart apache2
`

### Web

Connect to `http://MyServerIP/ocsreports`

Populate informations
`
MySQL login = ocs_adm
MySQL password = PASSWD
Name of Database = db23_ocs
MySQL HostName = localhost
MySQL Port = 3306
Enable SSL = NO
`

Click on « Click here to enter OCS-NG GUI »

Perform update if needed.

Click on « Click here to enter OCS-NG GUI »

Connect using default credentials : admin/admin

