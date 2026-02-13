# Lab

Amazon EBS (Elastic Block Store) is essentially a virtual hard drive that you attach to your EC2 virtual machines in AWS. Unlike S3 which stores individual files as objects, EBS acts like a traditional hard disk where you can install operating systems, run databases, and store data that needs to be constantly read and written to. When you shut down your EC2 instance, the EBS volume persists and keeps all your data, just like a physical hard drive would.

## Create a new EBS volume

> [!NOTE]
An instance "Lab" has already been set up for you

### How to create

EC2 > Volumes > Create volume

### Configs

<img width="768" height="605" alt="image" src="https://github.com/user-attachments/assets/3c836ef4-46d8-4966-ba5c-ef7513b994a4" />

#### Add tag

<img width="1425" height="235" alt="image" src="https://github.com/user-attachments/assets/5f5af536-c1b7-417a-a105-8e9bb830b0bc" />

## Attach the Volume to an Instance

<img width="1335" height="401" alt="image" src="https://github.com/user-attachments/assets/d0a594f8-5b5c-47aa-a695-bedccb23a028" />

<img width="1421" height="464" alt="image" src="https://github.com/user-attachments/assets/ff7e90f6-bbe5-4010-8df8-9f47d5bbae52" />



