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