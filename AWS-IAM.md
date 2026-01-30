# Lab

In this lab we cover AWS **identity** and **access management**.AWS Identity and Access Management (IAM) can be used to:

* Manage IAM Users and their access: You can create Users and assign them individual security credentials (access keys, passwords, and multi-factor authentication devices). You can manage permissions to control which operations a User can perform.

* Manage IAM Roles and their permissions: An IAM Role is similar to a User, in that it is an AWS identity with permission policies that determine what the identity can and cannot do in AWS. However, instead of being uniquely associated with one person, a Role is intended to be assumable by anyone who needs it.

* Manage federated users and their permissions: You can enable identity federation to allow existing users in your enterprise to access the AWS Management Console, to call AWS APIs and to access resources, without the need to create an IAM User for each identity.


## Add Users to Groups 

In the search box to the right of  Services, search for and choose IAM to open the IAM console.

<img width="941" height="174" alt="image" src="https://github.com/user-attachments/assets/f93ce396-b4fe-4ae6-86f0-412598c9b005" />


### Add user-1 to the S3-Support Group

IAM > User Groups > S3-Support > Add Users 

<img width="1391" height="490" alt="image" src="https://github.com/user-attachments/assets/84220834-851b-4f74-aa74-b4ed82b374fe" />

<img width="1121" height="550" alt="image" src="https://github.com/user-attachments/assets/48193d6e-8411-4b51-a983-a4718fd93f3e" />



### Add user-2 to the EC2-Support Group

Follow Steps from [How to](#add-user-1-to-the-s3-support-group)

<img width="1102" height="549" alt="image" src="https://github.com/user-attachments/assets/8d7be5b0-de33-49c9-ae87-7db16e4ea4d5" />

You have hired user-2 into a role where they will provide support for Amazon EC2.


### Add user-3 to the EC2-Admin Group

Follow Steps from [How to](#add-user-1-to-the-s3-support-group)

<img width="1111" height="551" alt="image" src="https://github.com/user-attachments/assets/1ed6db0b-b564-4a2b-9978-6526826a23df" />
 
You have hired user-3 as your Amazon EC2 administrator, who manage your EC2 instances.


## Sign-In and Test Users


### Copy the Sign-in URL for IAM users in this account to a text editor

<img width="1089" height="307" alt="image" src="https://github.com/user-attachments/assets/611053b0-3a64-4cb9-b368-a0330bcd7004" />

Paste the IAM users sign-in link into an incognito window 

### User-1 

**This User has read only access to Amazon S3**

IAM Username: `user-1`

Password: `Lab-Password1`

#### What you **CAN** view vs **CANT**

**CAN**

<img width="1408" height="584" alt="image" src="https://github.com/user-attachments/assets/001106b8-f456-4260-bf03-36ffcf9f4262" />

Since your user is part of the S3-Support Group in IAM, they have permission to view a list of Amazon S3 buckets and the contents

**CANT** 

<img width="1409" height="602" alt="image" src="https://github.com/user-attachments/assets/4c34e63f-0b7b-4e3b-acc2-77fd2819e08b" />

You cannot see any instances. Instead, you see a message that states You are not authorized to perform this operation. This is because this user has not been granted any permissions to access Amazon EC2.

### User-2

This user has read-only access to Amazon EC2

IAM Username: `user-2`

Password: `Lab-Password2`

#### What you can view 

<img width="1408" height="304" alt="image" src="https://github.com/user-attachments/assets/43127894-f866-45c6-a5db-4c95fb6ee8db" />

Can't actually modify, launch or terminate an instance but you can view them


### User-3

This user has view, start, and stop permissions for EC2 instances

IAM Username: `user-2`

Password: `Lab-Password2`

<img width="1407" height="293" alt="image" src="https://github.com/user-attachments/assets/c5a2dee5-fe3d-42d0-8aea-8e5fa063b46b" />

You now have the ability to stop an instance







