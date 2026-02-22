# Lab

## Secure The Database (mariadb) Server

MariaDB is an open-source relational database system that stores and manages structured data, and it was created as a drop-in replacement for MySQL. In this lab we are installing it as the database layer of our LAMP stack, where it will handle storing and retrieving data for any web applications we host on our Apache server.

### Start the mariadb server

```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

### Run mysql_secure_installation

Built-in security script that walks you through hardening your MariaDB installation by setting a root password, removing anonymous users, disabling remote root login, and dropping the default test database

```bash
sudo mysql_secure_installation
```

## Install phpMyAdmin

phpMyAdmin is a web-based interface that allows you to manage your MariaDB database through a browser instead of using command line commands. In this lab it gives us a visual way to interact with our database, making it easier to create, edit, and manage databases and tables without needing to type raw SQL queries.

### Install the required dependencies 

```bash
sudo dnf install php-mbstring php-xml -y
```

### Restart Apache

```bash
sudo systemctl restart httpd
```

### Restart php-fpm

```bash
sudo systemctl restart php-fpm
```

### Download a php source package into your /var/www/html directory

You're grabbing the phpMyAdmin installation files directly onto your EC2 instance by using wget with a download link copied from the official phpMyAdmin website

```bash
cd /var/www/html
wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
```

### Create a phpMyAdmin folder and extract the package into it 

```bash
mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1
rm phpMyAdmin-latest-all-languages.tar.gz
```

### 




