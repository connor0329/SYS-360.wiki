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

<img width="1421" height="677" alt="image" src="https://github.com/user-attachments/assets/42b43a55-9331-4512-9dbd-80718b562d99" />

#### Templates

<img width="1423" height="154" alt="image" src="https://github.com/user-attachments/assets/9d16970f-957b-43df-81b3-c5ec15d2363f" />

#### Settings

<img width="1424" height="654" alt="image" src="https://github.com/user-attachments/assets/54412946-c713-41c2-a9f6-710a5f610c8e" />

#### Instance Configuration

<img width="1420" height="403" alt="image" src="https://github.com/user-attachments/assets/aee52588-d0ac-4b19-91a0-29dacefabe55" />

Burstable classes are instance types that provide a baseline level of CPU performance but can temporarily "burst" to higher performance when needed, making them cost-effective for workloads that don't need full CPU power all the time.

#### Storage

<img width="1408" height="560" alt="image" src="https://github.com/user-attachments/assets/f317addb-b0d7-4968-87d3-633bc0349017" />

#### Connectivity

<img width="1031" height="521" alt="image" src="https://github.com/user-attachments/assets/4393c2f4-9679-4745-8b8a-a13c18d05090" />

#### Monitoring 

<img width="1293" height="519" alt="image" src="https://github.com/user-attachments/assets/8e4fefbf-ef7a-4d19-bdc8-afd055c12a81" />

Unchecked

### Copy the Endpoint field with Connection and Security within the newly created RDS DB Instance

Select the link (newly created instance) > Connectivity and Security

<img width="1214" height="655" alt="image" src="https://github.com/user-attachments/assets/dd8a8489-9e99-4fd7-85ad-8cbf0c96f7b0" />

## Interact with you Database

Access the webserver via AWS details and copy the IP

<img width="1142" height="392" alt="image" src="https://github.com/user-attachments/assets/38b05184-660a-4b96-86e9-43e5f37b55c8" />

* Select the RDS link at the top

### Filling out the RDS fields

<img width="1082" height="227" alt="image" src="https://github.com/user-attachments/assets/351e89ee-11e8-4ea7-a28c-bde5fbaf8b02" />

### What it returns

<img width="670" height="205" alt="image" src="https://github.com/user-attachments/assets/acb40317-9e0e-49ff-9274-4e836a084a76" />

The address book is a simple web application running on the EC2 web server that lets you create, edit, and delete contacts. It's being used in this lab purely as a way to test that our RDS database is working correctly — every time you add or change a contact, that data is being written to and read from the MySQL database we set up.

