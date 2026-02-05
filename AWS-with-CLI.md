# Lab


## Install AWS CLI

AWS CLI (Command Line Interface) is a unified tool that lets you manage and interact with Amazon Web Services directly from your terminal or command prompt using text commands. It provides an alternative to the AWS web console for creating, configuring, and managing AWS resources through scripts and automation.

Refer to: [Install Guide](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)

## Configure AWS CLI

AWS CLI uses an API to work with AWS services.  For security, the API requires a valid:

* Access Key
* Secret Key
* Session Token (not always - but is required with AWS Educate accounts)

**An API (Application Programming Interface) is a set of rules and protocols that allows different software applications to communicate and exchange data with each other. It acts as an intermediary that lets one program request services or information from another program in a standardized way.**

### Where to find the Keys and Token

<img width="1126" height="449" alt="image" src="https://github.com/user-attachments/assets/e22d81af-a044-4a87-9690-fcbb37f3a61b" />

These are only valid for 4 hours - so need to update the keys/token regularly

### Config

#### AWS CLI to use Token and Keys

```bash
mkdir .aws
cd .aws 
nano credentials
```

Paste the key and tokens you copied from the [above](#where-to-find-the-keys-and-token) step

#### Region Info 

```bash
cd .aws
nano config
```

<img width="178" height="50" alt="image" src="https://github.com/user-attachments/assets/96384171-35c5-457e-9b14-b0abac55d54a" />


## Launch an AWS Instance 

To use the CLI, you will need some info regarding your AWS configuration.  Notably:

* The name of your Key Pair
* The name of your Security Group
* The identifier of the AMI (image) that you want to launch

### Key Pair and Security Group 

#### Key Pair

<img width="1205" height="179" alt="image" src="https://github.com/user-attachments/assets/56ad2041-c763-460d-8374-8dd809f4f7a8" />

#### Security Group

<img width="1226" height="227" alt="image" src="https://github.com/user-attachments/assets/3b1fc5ba-e766-4aca-9885-ada9cadca352" />

### Find the AMI Identifier for the image you want to launch

You will need to specify the specific image you want to launch (CentOS, Windows, Ubuntu...) using the AMI ID#

<img width="920" height="493" alt="image" src="https://github.com/user-attachments/assets/344255ac-ed9d-45c9-9b84-b3a2321a736a" />

### Put it all together to launch an instance

Your are going to combine all of the above values to launch an instance 

```bash
aws ec2 run-instances --image-id ami-0532be01f26a3de55 --count 1 --instance-type t3.micro --key-name "SYS360 First EC2 Instance Key Pair" --security-groups Connor_SG_USnorth --region us-east-1
```

## Connect to Instance

To connect to your instance, you will need to Public IP or Public DNS name

```bash
aws ec2 describe-instances
```

<img width="655" height="467" alt="image" src="https://github.com/user-attachments/assets/9167151f-8fad-43f9-bc1b-1e3a8eaa43c9" />

You are going to use the two values to ssh

### SSH

You will need your private key, generated when making the key pair (Week2), that is you used when launching the instance

```bash
ssh -i "EC2 Key Pair SYS360.pem" ec2-user@ec2-54-82-45-114.compute-1.amazonaws.com
```

## Terminating EC2 Instance

```bash
aws ec2 describe-instances | grep InstanceId
```

<img width="671" height="29" alt="image" src="https://github.com/user-attachments/assets/621a7c8e-cceb-4504-9364-4ed623ea41f9" />

```bash
aws ec2 terminate-instances --instance-ids i-07937ea4a51aa5dba
```




