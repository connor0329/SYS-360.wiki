# Lab

## Install Wordpress

WordPress is a free, open-source content management system (CMS) that allows users to build and manage websites without needing to code. It powers over 40% of all websites on the internet and is widely used for everything from personal blogs to large e-commerce sites.

```bash
wget https://wordpress.org/latest.tar.gz
```

### Unzip and unarchive the installation package

```bash
tar -xzf latest.tar.gz
```

## Create a database user and database for your WordPress installation

### Start the database 

```bash
sudo service mysqld start
```

### Log in to the database server as the root user

```bash
mysql -u root -p
```

### Create a user and password for your MySQL database

```bash
CREATE USER 'connor'@'localhost' IDENTIFIED BY 'Lacrossekid3';
```

<img width="413" height="157" alt="image" src="https://github.com/user-attachments/assets/79ac03cb-1a9c-4191-8806-22c8ec4cd43a" />


### Create your database

```bash
CREATE DATABASE `wordpress-db`;
```

### Grant full privileges for your database to the WordPress user that you created earlier

```bash
GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "connor"@"localhost";
```

### Flush the database privileges to pick up all of your changes.

```bash
FLUSH PRIVILEGES;
exit
```

## Create and edit the wp-config.php file

The `wp-config.php` file is WordPress's main configuration file that tells WordPress how to connect to your database by storing key details like the database name, username, and password. It also holds security keys and salts that help encrypt user cookies, making your site more secure.

### Copy the wp-config-sample.php file to a file called wp-config.php

The WordPress installation folder contains a sample configuration file called wp-config-sample.php

```bash
cp wordpress/wp-config-sample.php wordpress/wp-config.php
```

* This creates a new configuration file and keeps the original sample file intact as a backup

### Edit the wp-config.php file and enter values for your installation

```bash
nano wordpress/wp-config.php
```

<img width="523" height="225" alt="image" src="https://github.com/user-attachments/assets/743ac4d2-1159-4c72-80b9-40ba0d88a839" />

#### Authentication Unique Keys and Salts

<img width="702" height="276" alt="image" src="https://github.com/user-attachments/assets/404d7ae0-0f22-4ff1-927c-1d80e7ac8e55" />

These KEY and SALT values provide a layer of encryption to the browser cookies that WordPress users store on their local machines. Basically, adding long, random values here makes your site more secure. You can create unique values by visiting (https://api.wordpress.org/secret-key/1.1/salt/) to randomly generate a set of key values that you can copy and paste into your wp-config.php file.

## Install your WordPress files under the Apache document root

```bash
cp -r wordpress/* /var/www/html/
```

## Allow WordPress to use permalinks

WordPress permalinks need to use Apache .htaccess files to work properly, but this is not enabled by default on Amazon Linux

```bash
sudo nano /etc/httpd/conf/httpd.conf
```

<img width="565" height="320" alt="image" src="https://github.com/user-attachments/assets/7c177f54-562d-4e1f-a7a2-c420cb0e2aa8" />


By default, Apache ignores .htaccess files for security and performance reasons — AllowOverride All tells Apache to actually read and apply any rules written in those


## Install the PHP graphics drawing library

The PHP GD (Graphics Draw) library is a PHP extension that enables your server to create and manipulate images. WordPress uses it for things like cropping and resizing images that you upload to your site.

```bash
sudo yum install php-gd
```

## Run the WordPress installation script

Enter your server's public DNS as URL

<img width="733" height="773" alt="image" src="https://github.com/user-attachments/assets/6f1b6f7f-6fe9-41ff-8a22-535480a38ae3" />


