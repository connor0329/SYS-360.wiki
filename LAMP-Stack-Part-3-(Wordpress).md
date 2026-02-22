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