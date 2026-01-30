# Lab


## Launch an EC2 Instance

An EC2 instance is a virtual server/computer running in Amazon's cloud that you can configure and access remotely. In AWS Academy Sandbox, it's a temporary virtual machine you use for hands-on practice that automatically shuts down when your lab session ends.

Search EC2 at top
Go to EC2 Dashboard

<img width="754" height="337" alt="image" src="https://github.com/user-attachments/assets/416e3238-3ac8-47b9-823e-9023ea2bf612" />

Click on Instances from the side menu

<img width="758" height="284" alt="image" src="https://github.com/user-attachments/assets/b9092865-bfdd-406a-83b3-9ee8d3238fd6" />

"Launch instances" button will take you to "Launch an Instance" page

<img width="668" height="268" alt="image" src="https://github.com/user-attachments/assets/70935950-7f68-4c41-abc5-61b6d4f8cbcb" />

<img width="1406" height="711" alt="image" src="https://github.com/user-attachments/assets/7bdca337-95ad-47ee-a365-843213bd1e76" />

Use your name for the Name field under Name and tags

<img width="937" height="163" alt="image" src="https://github.com/user-attachments/assets/6065433d-3a78-40fe-a8c9-7a8d1c32e60c" />

Other Settings: Amazon Linux, t3.micro free tier, Default key pair (vockey)

<img width="911" height="370" alt="image" src="https://github.com/user-attachments/assets/d713f21b-f8a4-4b4c-8dd3-863585276e06" />

<img width="936" height="463" alt="image" src="https://github.com/user-attachments/assets/1ea7e9fe-a485-4d14-9e8c-90e41e60b65c" />

Create new Security group that allows Inbound SSH for anywhere

<img width="902" height="373" alt="image" src="https://github.com/user-attachments/assets/d304c710-7a63-44f7-b671-5b1575b74767" />

Launch instance

<img width="476" height="521" alt="image" src="https://github.com/user-attachments/assets/7c276eda-02fd-47e3-876f-7a0980ba0a12" />

It will take a few minutes to initialize


## SSH to Instance (from Macbook)

SSH'ing into an instance means using the SSH (Secure Shell) protocol to remotely connect to and control your EC2 virtual server through a command-line terminal. You use your private key file (.pem) to securely authenticate and access the Linux command line of your running EC2 instance, allowing you to manage it as if you were sitting at that computer.

Choose the  AWS Details link 

<img width="1095" height="61" alt="image" src="https://github.com/user-attachments/assets/f4f581bc-d52c-4f53-8fcd-b85708f3645e" />

Choose the Download PEM button and save the labsuser.pem file.

<img width="367" height="508" alt="image" src="https://github.com/user-attachments/assets/0ccfcfe6-a88a-47bb-a167-3493c79e66a4" />

Open terminal, change directory `cd` to the directory where the .pem file was downloaded

`cd Downloads`

Change the permissions on the key to be read only

`chmod 400 "AWS Academy Lab Leaner.pem"`

* needs quotes around filenames with spaces

Return to the AWS Management Console, and in the EC2 service, choose Instances.

<img width="1394" height="281" alt="image" src="https://github.com/user-attachments/assets/64ca3b25-2ae5-4416-a9ce-c84d81ce5578" />

* Check the box next to the instance you want to connect to

In the Description tab, copy the IPv4 Public IP value.

<img width="1167" height="254" alt="image" src="https://github.com/user-attachments/assets/bf270a98-24c3-4ab3-a357-6ccb7d4e1d26" />

Return to the terminal window and run this command

`ssh -i "AWS Academy Learner Lab.pem" ec2-user@44.223.47.119`







