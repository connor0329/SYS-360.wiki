# Lab

In this lab, we are setting up a web server on an AWS EC2 instance running Amazon Linux 2. The process involves installing and configuring Apache (the web server), MariaDB (the database), and PHP, which together form a LAMP stack. We walk through updating the system packages, installing the required software, starting the Apache service, and adjusting file permissions so our user account can manage web content. We then open port 80 on the instance's security group to allow incoming web traffic, and verify everything is working by loading the Apache default page and a simple PHP info page from a browser. By the end, we have a running web server capable of hosting dynamic, database-backed web pages.

## Prepare the LAMP server

A LAMP stack is a combination of four open-source technologies — Linux, Apache, MariaDB (or MySQL), and PHP — that work together to host and serve dynamic websites. Linux serves as the operating system, Apache handles incoming web requests, MariaDB stores and manages data, and PHP processes server-side logic to generate web pages dynamically.

### Launch an Amazon linux 2 EC2 instance

<img width="950" height="691" alt="image" src="https://github.com/user-attachments/assets/f95550b3-1cf1-42e7-98ab-1bff99299296" />

Make sure to use your already created key pair and security group

### Connect to you instance via SSH

```bash
ssh -i "EC2 Key Pair SYS360.pem" ec2-user@3.80.82.77
```

### Install lamp-mariadb and php repositories

This step adds the necessary software repositories to your system so that Amazon Linux 2 knows where to download the correct versions of MariaDB and PHP when you install them.

```bash
sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2
```

* Amazon Linux Extras repositories to get the latest versions of the LAMP MariaDB and PHP packages