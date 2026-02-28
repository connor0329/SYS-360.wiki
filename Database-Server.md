# Lab

Before starting this lab, there is already an EC2 instance (web server) running inside a pre-configured network called Lab VPC. This web server hosts a simple address book application and already has a security group attached to it called the Web Security Group, which controls what traffic can reach it. The lab also has subnets already created across two different physical AWS locations, which we'll use to set up our database in a way that keeps it running even if one location goes down. Our job is to create and configure a MySQL database using Amazon RDS, then connect it to that existing web application so it has a place to store and retrieve data.

## Create a Security Group for an RDS DB Instance

### Locating

Search > VPC > Security Groups (left nav panel)

A VPC (Virtual Private Cloud) is your own isolated section of the AWS cloud where you can launch resources like EC2 instances and RDS databases. It acts as a private network that you control, defining how resources communicate with each other and the internet.

### Security Group Creation

<img width="649" height="268" alt="image" src="https://github.com/user-attachments/assets/cf7f9b8a-651d-4f9e-980f-e3af53eef932" />

#### Add a rule to permit access from the Web Security Group

<img width="1178" height="283" alt="image" src="https://github.com/user-attachments/assets/cae55221-8d69-4cfb-802f-d220ba81b088" />

## Create a DB Subnet Group 

Search > Aurora and RDS > Subnet Groups

A DB subnet group is a collection of subnets across multiple Availability Zones that tells RDS where it's allowed to place your database instances. In this lab, we're using it to designate two private subnets in different Availability Zones so RDS can deploy our Multi-AZ MySQL database across them

### Creation of DB Subnet Group

<img width="1011" height="364" alt="image" src="https://github.com/user-attachments/assets/5880a4a1-44cd-46e7-9fe5-9bdd531b4a10" />

#### Add subnets 

<img width="1420" height="578" alt="image" src="https://github.com/user-attachments/assets/9524ee1e-74c9-4f56-b757-f15d1e4c7985" />


## Create an Amazon RDS DB Instance

Search > Aurora and RDS > Databases (left nav panel)

An RDS DB instance is simply a managed database running in the cloud that AWS handles for you, taking care of things like hardware, setup, and maintenance. In this lab, we're launching a MySQL RDS instance inside our Lab VPC so our web application has a database to store and retrieve contact information from.

### Creation of RDS DB Instance 

<img width="1425" height="156" alt="image" src="https://github.com/user-attachments/assets/2128cbb6-f798-4456-9266-4e9ae61b97da" />

#### Engine options 

<img width="1425" height="409" alt="image" src="https://github.com/user-attachments/assets/012c50ad-8cc8-4953-9dc6-a079bf0c0b22" />

#### Templates

<img width="1423" height="154" alt="image" src="https://github.com/user-attachments/assets/9d16970f-957b-43df-81b3-c5ec15d2363f" />

#### Settings





