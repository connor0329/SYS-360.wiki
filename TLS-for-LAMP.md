# Lab

TLS (Transport Layer Security) is a cryptographic protocol that encrypts communication between two parties over a network, most commonly between a web browser and a server. It ensures that data in transit is private, authenticated, and hasn't been tampered with.

## Connect to your LAMP Stack instance from week 5

[[LAMP Stack Part 1]]

```bash
ssh -i "EC2 Key Pair SYS360.pem" ec2-user@54.160.198.140
```
 

## Add TLS support by installing the Apache module

mod_ssl is the Apache module that actually enables HTTPS/TLS support — without it, Apache can only serve unencrypted HTTP traffic

```bash
sudo yum install -y mod_ssl
```


Your instance now has the following files that you use to configure your secure server and create a certificate for testing:

`/etc/httpd/conf.d/ssl.conf`

## Generate a self-signed dummy certificate and key for testing

Apache requires a certificate and private key to be present in order to start the TLS/HTTPS service, so the self-signed dummy certificate is used as a placeholder for testing purposes since we don't have a real CA-issued certificate

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/pki/tls/private/localhost.key -out /etc/pki/tls/certs/localhost.crt
```

Do this for the Options:

* US
* VT
* Burlington
* Champlain
* ITS
* <Yourname>
* <Yourname>@mymail.champlain.edu




