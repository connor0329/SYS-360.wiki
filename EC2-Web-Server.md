# Lab

We're setting up a complete web server on AWS from scratch. The lab involves launching a free-tier EC2 instance with Linux, installing a web server like Apache on it, creating a custom homepage that displays our name and date, and configuring SSH to allow password authentication for a new user account we create. By the end, we'll have a fully functional web server accessible from our browser and a secondary way to connect via SSH beyond just using the original key pair. Once everything's working and documented with screenshots, we terminate the instance to avoid any charges.

## Install a Web Service

### Apache Install

```bash
sudo yum install httpd -y
```

### Enable and Start

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

### Verify 

```bash
sudo systemctl status httpd
```

## Creat a Custom Homepage 

### Navigate to the web server's document root

```bash
cd /var/www/html
```

### Create your custom index.html file

```bash
sudo nano index.html 
```
<img width="569" height="262" alt="image" src="https://github.com/user-attachments/assets/726e4417-a32c-4deb-b0c3-baab7c767e3b" />


### Access From your Machine

<img width="487" height="219" alt="image" src="https://github.com/user-attachments/assets/eed1c3b7-98e6-4413-8fef-454f22ef6554" />

Access by entering your public IP into web browser (54.89.198.220)

## Create a new user on your instance and allow password SSH for that user

### New User

```bash
sudo adduser connor
sudo passwd connor
sudo usermod -aG wheel connor
```

### Enable Password Authentication

```bash
sudo nano /etc/ssh/sshd_config
```

<img width="570" height="80" alt="image" src="https://github.com/user-attachments/assets/cee08dd0-4000-46af-950e-2c7d5bc2b838" />

```bash
sudo systemctl restart sshd
```


### Test

<img width="569" height="187" alt="image" src="https://github.com/user-attachments/assets/4f226f13-2350-4da5-ab42-130bf1475dc9" />


