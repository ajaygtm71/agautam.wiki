# Building icinga2

The instructions provided below specify the steps to build [icinga2](https://github.com/Icinga/icinga2) v2.10.5 on Linux on IBM Z for following distributions:
* RHEL (7.4, 7.5, 7.6)
* SLES (12.4, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _For some commands `sudo env PATH=$PATH` maybe required on RHEL/SLES if it fails saying command not found._
* _Replace user `www-data` with `apache` in RHEL and `wwwrun` in SLES wherever required below._

### 1. Install the dependencies
   ```bash
   export SOURCE_ROOT=/<source_root>/
   ```  
* RHEL (7.4, 7.5, 7.6)
    ```bash
	sudo yum -y install git cmake make gcc-c++ flex bison openssl-devel boost-devel systemd-devel mysql-devel postgresql-devel libedit-devel libstdc++-devel pkgconfig mailx libxml2 automake make autoconf m4 libtool gettext mariadb-server mariadb vim httpd wget tar libxml2-devel libcurl-devel libicu-devel openldap-devel zip unzip gd libpng-devel httpd-devel libjpeg-devel ImageMagick-devel
    ```  
    * Install Nagios Plugins
       ```bash
       cd $SOURCE_ROOT/
       git clone https://github.com/nagios-plugins/nagios-plugins.git
       cd nagios-plugins/
       git checkout release-2.2.1
       ./tools/setup
       ./configure
       make 
      sudo make install
       ```
	
    * Install PHP
       ```bash
       cd $SOURCE_ROOT/
       wget http://www.php.net/distributions/php-7.0.23.tar.gz
       tar xvzf php-7.0.23.tar.gz
       cd php-7.0.23
       ./configure --with-apxs2=/usr/bin/apxs --without-pcre-jit --with-openssl --enable-soap --enable-phar --with-libxml-dir=/usr/lib64 --with-mysqli --with-jpeg-dir=/usr/include/jpeglib.h --with-png-dir --with-pdo_mysql --with-pdo_pgsql --with-curl --enable-mbstring --enable-intl --enable-zip  --enable-bcmath --with-gettext --with-ldap --with-libdir=lib64 --with-openssl --with-gd --with-config-file-path=/usr/local/php
       make
       sudo make install
       sudo cp $SOURCE_ROOT/php-7.0.23/php.ini-development /usr/local/php/php.ini
       export PATH=/usr/local/bin/:$PATH
       ```	
* SLES (12.4, 15)
    ```bash
    sudo zypper  install -y git cmake make gcc-c++ flex bison openssl-devel boost-devel systemd-devel mysql-devel postgresql-devel libedit-devel libstdc++-devel pkgconfig mailx libxml2 automake make autoconf m4 libtool gettext mariadb-server mariadb vim httpd wget tar libxml2-devel libcurl-devel libicu-devel zip unzip gd libpng-devel libjpeg-devel ImageMagick-devel mysql mysql-client which apache2-devel php7-mysql php7-devel php7-mbstring php7-openssl  apache2-mod_php7 php7-curl php7-gettext php7-intl php7-ctype glibc-locale glibc-i18ndata
    ```
* Ubuntu (16.04, 18.04)
    ```bash
    sudo apt-get update
    sudo apt-get -y install vim git locales cmake make build-essential libssl-dev libboost-all-dev bison flex libmysqlclient-dev libpq-dev libyajl-dev libedit-dev monitoring-plugins php-intl php-imagick mysql-server mysql-client libapache2-mod-php apache2 php-fpm mailutils php-gd php-pgsql php-xml php-curl php-mysql php-ldap php-mockery php-mbstring phpunit php wget
    ```	

* Install imagick (RHEL/SLES)
    ```bash
    cd $SOURCE_ROOT/
    wget http://pecl.php.net/get/imagick-3.4.3.tgz
    tar -xvf imagick-3.4.3.tgz
    cd imagick-3.4.3
    phpize
    ./configure --with-php-config=/usr/local/bin/php-config (RHEL)
    ./configure --with-php-config=/usr/bin/php-config (SLES)
    make
    sudo make install
    ```

### 2. Build icinga2 
   ```bash
   cd $SOURCE_ROOT/
   git clone https://github.com/icinga/icinga2.git && cd icinga2
   git checkout v2.10.5
   mkdir release && cd release
   cmake ..      (For Ubuntu)
   cmake ..  -DICINGA2_PLUGINDIR=/usr/local/nagios/libexec   (For RHEL/SLES)
   cd ..
   make -C release
   sudo make install -C release
   export PATH=$PATH:/usr/local/sbin
   ```
### 3. Testing (Optional)
   ```bash
   cd $SOURCE_ROOT/icinga2
   make test -C release
   ```

### 4. Apache Http Server configuration
  * RHEL (7.4, 7.5, 7.6)
     * Edit `/etc/httpd/conf/httpd.conf`
       ```diff
       @@ -149,7 +149,7 @@
            # It can be "All", "None", or any combination of the keywords:
            #   Options FileInfo AuthConfig Limit
            #
       -    AllowOverride None
       +    AllowOverride All
  
            #
            # Controls who can get stuff from this server.
       @@ -352,3 +352,9 @@
        #
        # Load config files in the "/etc/httpd/conf.d" directory, if any.
       IncludeOptional conf.d/*.conf
       +ServerName localhost
       +AddType application/x-httpd-php .php
       +<Directory />
       +DirectoryIndex index.php index.html
       +</Directory>
       +LoadModule php7_module        /usr/lib64/httpd/modules/libphp7.so
       ```
  * SLES (12.4, 15)
     * Edit `/etc/apache2/httpd.conf`

       ```diff
       @@ -226,3 +226,18 @@
        #       putting its name into APACHE_CONF_INCLUDE_FILES in 
        #       /etc/sysconfig/apache2 -- this will make system updates 
        #       easier :) 
       +ServerName localhost 	 
       +AddType application/x-httpd-php .php 	
       +AddHandler cgi-script .cgi 	
       +<Directory /> 	
       +DirectoryIndex index.php index.html index.var 	
       +</Directory> 	
       +LoadModule php7_module /usr/lib64/apache2/mod_php7.so 	
       +LoadModule rewrite_module /usr/lib64/apache2/mod_rewrite.so 	
       +LoadModule version_module /usr/lib64/apache2/mod_version.so 	
       +DocumentRoot /srv/www/htdocs 	
       +<Directory /srv/www/htdocs>  	
       +Options Indexes FollowSymLinks 	
       +AllowOverride all 	
       +Require all granted 	
       +</Directory> 		        
       ```
     * Edit `/etc/apache2/default-server.conf`  
       
       ```diff
       @@ -21,11 +21,11 @@
               # for more information.
               # NOTE: For directories where RewriteRule is used, FollowSymLinks
               # or SymLinksIfOwnerMatch needs to be set in Options directive.
       -       Options None
       +       Options Indexes FollowSymLinks
               # AllowOverride controls what directives may be placed in .htaccess files.
               # It can be "All", "None", or any combination of the keywords:
               #   Options FileInfo AuthConfig Limit
       -       AllowOverride None
       +       AllowOverride All
               # Controls who can get stuff from this server.
               <IfModule !mod_access_compat.c>
                       Require all granted
       ```
  * Ubuntu 16.04
     * Edit `/etc/apache2/apache2.conf`

         ```diff
        @@ -219,3 +219,8 @@
         IncludeOptional sites-enabled/*.conf

         # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory />
        +DirectoryIndex index.php
        +</Directory>
         ```
  * Ubuntu 18.04
     * Edit `/etc/apache2/apache2.conf`

         ```diff
        @@ -225,3 +225,8 @@
         IncludeOptional sites-enabled/*.conf

         # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory />
        +DirectoryIndex index.php
        +</Directory>
         ```
#### Update php.ini file
  * Ubuntu 16.04
     * Edit `/etc/php/7.0/apache2/php.ini`
     ```diff 
     @@ -921,7 +921,7 @@
     [Date]
     ; Defines the default timezone used by the date functions
     ; http://php.net/date.timezone
     -;date.timezone =
     + date.timezone = 'Asia/Kolkata'

     ; http://php.net/date.default-latitude
     ;date.default_latitude = 31.7667
     ```
  * Ubuntu 18.04
     * Edit `/etc/php/7.2/apache2/php.ini`
     ```diff 
     @@ -938,7 +938,7 @@
     [Date]
     ; Defines the default timezone used by the date functions
     ; http://php.net/date.timezone
     -;date.timezone =
     + date.timezone = 'Asia/Kolkata'

     ; http://php.net/date.default-latitude
     ;date.default_latitude = 31.7667
     ```

  * RHEL (7.4, 7.5, 7.6)
     * Edit `/usr/local/php/php.ini`
     ```diff 
     @@ -847,7 +847,7 @@
      ;;;;;;;;;;;;;;;;;;;;;;
      ; Dynamic Extensions ;
      ;;;;;;;;;;;;;;;;;;;;;;
     -
     +extension=imagick.so
     ; If you wish to have an extension loaded automatically, use the following
     ; syntax:
     ;
     @@ -921,7 +921,7 @@
     [Date]
     ; Defines the default timezone used by the date functions
     ; http://php.net/date.timezone
     -;date.timezone =
     +date.timezone = 'Asia/Kolkata'

     ; http://php.net/date.default-latitude
     ;date.default_latitude = 31.7667
     ```
  * SLES (12.4, 15)
     * Edit `/etc/php7/apache2/php.ini`
     ```diff 
	 @@ -847,7 +847,7 @@
      ;;;;;;;;;;;;;;;;;;;;;;
      ; Dynamic Extensions ;
      ;;;;;;;;;;;;;;;;;;;;;;
     -
     +extension=imagick.so
     ; If you wish to have an extension loaded automatically, use the following
     ; syntax:
     ;
     @@ -921,7 +921,7 @@
     [Date]
     ; Defines the default timezone used by the date functions
     ; http://php.net/date.timezone
     -;date.timezone =
     +date.timezone = 'Asia/Kolkata'

     ; http://php.net/date.default-latitude
     ;date.default_latitude = 31.7667
	 ```

### 5. Setting Up Icinga2 REST API
You can run the CLI command icinga2 api setup to enable the api feature and set up certificates as well as a new API user `root` with an auto-generated password in the `/usr/local/etc/icinga2/conf.d/api-users.conf` configuration file:
   ```bash 
   sudo groupadd icinga
   sudo groupadd icingacmd
   sudo useradd -c "icinga" -s /sbin/nologin -G icingacmd -g icinga icinga
   sudo usermod -a -G icingacmd www-data
   sudo chown -R icinga:icinga /usr/local/var/
   sudo /usr/local/lib/icinga2/prepare-dirs /usr/local/etc/sysconfig/icinga2
   sudo icinga2 api setup  
   ``` 
_**Note:**_ Replace `www-data` with `apache` in RHEL and `wwwrun` in SLES. 

### 6. Run Icinga2
   ```bash 
    nohup sudo icinga2 daemon & 
   ``` 

### 7. Installing Icinga Web2
#### 7.1 Getting the Source
   ```bash
   cd $SOURCE_ROOT/
   git clone https://github.com/Icinga/icingaweb2.git icingaweb2
   cd icingaweb2
   git checkout v2.6.3
   ```

#### 7.2 Generate icingaweb2.conf

 * RHEL (7.4, 7.5, 7.6)
   ```bash
   cd $SOURCE_ROOT/icingaweb2
   sudo touch /etc/httpd/conf.d/icingaweb2.conf
   sudo chmod 777 /etc/httpd/conf.d/icingaweb2.conf
   sudo env PATH=$PATH ./bin/icingacli setup config webserver apache --document-root $SOURCE_ROOT/icingaweb2/public > /etc/httpd/conf.d/icingaweb2.conf
   sudo httpd -k restart
   ```
 * SLES (12.4, 15)
   ```bash
   cd $SOURCE_ROOT/icingaweb2
   sudo touch /etc/apache2/conf.d/icingaweb2.conf
   sudo chmod 777 /etc/apache2/conf.d/icingaweb2.conf
   sudo env PATH=$PATH ./bin/icingacli setup config webserver apache --document-root $SOURCE_ROOT/icingaweb2/public > /etc/apache2/conf.d/icingaweb2.conf
   sudo echo -e "LoadModule rewrite_module /usr/lib64/apache2/mod_rewrite.so" >> /etc/apache2/conf.d/icingaweb2.conf
   sudo a2enmod rewrite
   sudo a2enmod php
   sudo httpd -k restart
   ```   
 * Ubuntu (16.04, 18.04)
   ```bash
   cd $SOURCE_ROOT/icingaweb2
   sudo touch /etc/apache2/conf-available/icingaweb2.conf
   sudo chmod 777 /etc/apache2/conf-available/icingaweb2.conf
   sudo ./bin/icingacli setup config webserver apache --document-root $SOURCE_ROOT/icingaweb2/public > /etc/apache2/conf-available/icingaweb2.conf
   sudo a2enconf icingaweb2
   sudo service apache2 reload
   sudo a2enmod rewrite
   sudo service apache2 restart
   ```
 
#### 7.3 Database Setup
#### Start MySQL service  

   _**Note:**_ For reference, click [here](http://dev.mysql.com/doc/refman/5.7/en/postinstallation.html)

   ```bash
   mysql -u root -p
   CREATE DATABASE icingaweb2;
   GRANT ALL ON icingaweb2.* TO icingaweb2@localhost IDENTIFIED BY 'CHANGEME';
   CREATE DATABASE icinga;
   GRANT SELECT, INSERT, UPDATE, DELETE, DROP, CREATE VIEW, INDEX, EXECUTE ON icinga.* TO 'icinga'@'localhost' IDENTIFIED BY 'icinga';
   quit
   ``` 
   Import the Icinga2 IDO schema Enable the IDO MySQL module
   
   ```bash
   sudo mysql -u root -p icinga < /usr/local/share/icinga2-ido-mysql/schema/mysql.sql
   sudo env PATH=$PATH icinga2 feature enable ido-mysql
   ```
   
#### 7.4 Preparing Icinga Web2 Setup
   ```bash
   sudo addgroup --system icingaweb2
   sudo usermod -a -G icingaweb2 www-data
   sudo service apache2 restart
   cd $SOURCE_ROOT/icingaweb2
   sudo ./bin/icingacli setup config directory
   sudo ./bin/icingacli setup token create;
   ```
_**Note:**_ Replace `www-data` with `apache` in RHEL and `wwwrun` in SLES.

#### 7.5 Access Web UI
Finally visit Icinga Web2 in your browser to access the setup wizard and complete the installation: 
   ```bash
   http://<HOST_IP>:80/icingaweb2/setup
   ```

**_Note:_** Change `Database host` from `localhost` to `127.0.0.1` if you get the error `"SQLSTATE[HY000] [2002] No such file or directory"`. 
### 8. Testing icingaweb2 (Optional) 
   ```bash
   cd $SOURCE_ROOT/icingaweb2
   sudo locale-gen en_US.UTF-8 de_DE.UTF-8 fr_FR.UTF-8 (For Ubuntu)
   test/setup_vendor.sh
   php vendor/phpunit.phar -c modules/test/phpunit.xml
   ```   

### References:

https://github.com/Icinga/icinga2

https://github.com/Icinga/icingaweb2
