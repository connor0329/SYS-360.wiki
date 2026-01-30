# Lab

In this We're launching a virtual Linux server on AWS, connecting to it remotely, and then shutting it down when we're done. The lab walks through starting up an EC2 instance, configuring it with the right security settings so we can access it, connecting to the server using SSH from our computer, and finally terminating the instance to avoid charges. 

## Launch an EC2 Instance 

Refer to [[EC2 Instance]]


## SSH from your computer into the Instance

You created a key pair last week. As long as you selected that key pair to be used in this instance you can use your private key to SSH passwordless.

`ssh -i "EC2 Key Pair SYS360.pem ec2-user@54.158.20.245"`

<img width="573" height="256" alt="image" src="https://github.com/user-attachments/assets/ad18e643-2b5a-482a-abdc-8a918c1d4fd0" />


## Terminate Instance 

<img width="1168" height="232" alt="image" src="https://github.com/user-attachments/assets/9995815c-cb59-41fa-9de2-3b5f63fb0988" />

<img width="1152" height="250" alt="image" src="https://github.com/user-attachments/assets/0c06c8ee-824f-489b-a336-362140bc6f87" />
