# Lab

In this lab, we are setting up a web server on an AWS EC2 instance running Amazon Linux 2. The process involves installing and configuring Apache (the web server), MariaDB (the database), and PHP, which together form a LAMP stack. We walk through updating the system packages, installing the required software, starting the Apache service, and adjusting file permissions so our user account can manage web content. We then open port 80 on the instance's security group to allow incoming web traffic, and verify everything is working by loading the Apache default page and a simple PHP info page from a browser. By the end, we have a running web server capable of hosting dynamic, database-backed web pages.

## Prepare the LAMP server

A LAMP stack is a combination of four open-source technologies — Linux, Apache, MariaDB (or MySQL), and PHP — that work together to host and serve dynamic websites. Linux serves as the operating system, Apache handles incoming web requests, MariaDB stores and manages data, and PHP processes server-side logic to generate web pages dynamically.

### Launch an Amazon linux 2 EC2 instance

<img width="950" height="691" alt="image" src="https://github.com/user-attachments/assets/f95550b3-1cf1-42e7-98ab-1bff99299296" />

Make sure to use your already created key pair and security group

### Make sure your security group allows HTTP and HTTPS connections

<img width="1216" height="584" alt="image" src="https://github.com/user-attachments/assets/3269c7e6-d3c1-4f61-90a6-93ae007b079f" />

### Connect to you instance via SSH

```bash
ssh -i "EC2 Key Pair SYS360.pem" ec2-user@3.80.82.77
```

### Install the latest versions of Apache web server and PHP packages


```bash
sudo dnf install -y httpd wget php-fpm php-mysqli php-json php php-devel
```

### Start the Apache web server

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

### Setting File Permissions

To allow the ec2-user account to manipulate files in this directory, you must modify the ownership and permissions of the directory

#### Add your user (in this case, ec2-user) to the apache group

```bash
sudo usermod -a -G apache ec2-user
```

#### Log out and then log back in again to pick up the new group

```bash
exit 
groups
```

#### Change the group ownership of /var/www and its contents to the apache group

```bash
sudo chown -R ec2-user:apache /var/www
```

#### Change the directory permissions of /var/www and its subdirectories

This is so we can add group write permissions and set the group ID on future subdirectories

```bash
sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
```

#### Recursively change the file permissions of /var/www and its subdirectories

This is also so we can add group write permissions

```bash
find /var/www -type f -exec sudo chmod 0664 {} \;
```

## Test Your LAMP Server 

If your server is installed and running, and your file permissions are set correctly, your ec2-user account should be able to create a PHP file in the /var/www/html directory that is available from the internet.

### Create a PHP file in the Apache document root

```bash
echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php
```

### In a web browser, type the URL of the file that you just created

The URL is the public DNS address of your instance followed by a forward slash and the file name

<img width="478" height="198" alt="image" src="https://github.com/user-attachments/assets/332b2ff8-a5dc-4cb7-9942-c2e238e485bf" />

<img width="972" height="889" alt="image" src="https://github.com/user-attachments/assets/bc6ff7ae-32d3-4c3d-a211-fde41fa93713" />
