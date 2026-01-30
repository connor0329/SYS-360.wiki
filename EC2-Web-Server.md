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
