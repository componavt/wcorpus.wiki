## Minimum requirements
Minimum requirements for your PHP installation are as follows:
> PHP >= 7

# Introduction #

Let's setup LAMP and laravel. 

Enable mod_rewrite for Apache 2.4 (read [How to enable mod_rewrite for Apache 2.2](http://stackoverflow.com/questions/869092/how-to-enable-mod-rewrite-for-apache-2-4), [Enabling mod_rewrite on Windows Apache for URL rewriting](https://webdevdoor.com/php/mod_rewrite-windows-apache-url-rewriting).

## Windows ##
Read [How To easy install Apache 2.4 and PHP 7 on Windows](http://www.awesomeprojects.xyz/2016/05/how-to-manually-install-apache-24-and.html).

[Installing Apache 2.4 and PHP 7 for Development on Windows](https://danielarancibia.wordpress.com/2015/09/27/installing-apache-2-4-and-php-7-for-development-on-windows/).

Apache http.conf should be:
```
DocumentRoot "E:/all/projects/git/wcorpus"
<Directory "E:/all/projects/git/wcorpus">
...
</Directory>

<VirtualHost *:80>
   DocumentRoot  E:/all/projects/git/wcorpus/public
</VirtualHost>
```

Update Composer:
```
composer self-update
```


## Ubuntu ##
Git clone wcorpus project.

```
composer install
php artisan migrate REM: optional
```

## Install Laravel

See Laravel [installation](https://laravel.com/docs/5.4#installation).

Download the Laravel installer using Composer:
```
composer global require "laravel/installer"
```

### Variant 1. WCorpus project

```
composer install
```

### Variant 2. Create new project 

Create an empty project:
```
laravel new wcorpus
```


## GitHub

Clone the git repository to the created 'wcorpus-git' folder:
```
$ git clone https://github.com/componavt/wcorpus.git wcorpus-git
```

Copy all files from Git to the new wcorpus folder:
```
$ cp -a wcorpus-git/. wcorpus/
```

Remove the folder `wcorpus-git`:
```
rm -rf wcorpus-git
```


## Laravel framework file permission

See [Laravel framework file permission - Security](https://laracasts.com/discuss/channels/general-discussion/laravel-framework-file-permission-security)

```
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```

## Laravel keys

```
php artisan key:generate
```

# MySQL #

Download the latest [Wikisource dump](http://download.wikimedia.org/backup-index.html) (...-pages-articles.xml.bz2, ...-pagelinks.sql.gz and ...-categorylinks.sql.gz)

Import Wikisource database files into local MySQL database.


Case 1) Let's parse a ruwikisource database and fill the wcorpus database.
```
CREATE DATABASE ruwikisource20170201;
CREATE DATABASE wcorpus;

CREATE USER 'wcorpus'@'localhost' IDENTIFIED BY 'some password';
GRANT SELECT ON ruwikisource20170201.* TO wcorpus@'localhost' identified by 'some password';
GRANT ALL ON wcorpus.* TO wcorpus@'localhost' identified by 'some password';
FLUSH PRIVILEGES;
```

Case 2) Let's upload to the MySQL the ready wcorpus database.
```
CREATE DATABASE wcorpus;
USE wcorpus;
SET NAMES utf8;
SOURCE wcorpus.sql
```

## .env
Renamed the .env.example file to .env

Type passwords in the .env file: 
```
DB_DATABASE=wcorpus
DB_USERNAME=wcorpus
DB_PASSWORD=secret

## Wikisource Database ##
DB_WIKI_USERNAME=wcorpus
DB_WIKI_USERPASS=secret
DB_WIKI_DATABASE=ruwikisource20170201
## eo Wikisource Database ##
