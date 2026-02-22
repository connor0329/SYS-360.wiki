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