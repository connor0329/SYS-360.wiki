# Lab

## Create an AWS KMS Key

An AWS KMS (Key Management Service) key is a cryptographic key stored and managed in AWS that is used to encrypt and decrypt your data. It lets you control who has access to your encrypted data and keeps a log of every time the key is used for security and compliance purposes.

<img width="706" height="97" alt="image" src="https://github.com/user-attachments/assets/9ef1104d-0368-4811-b859-327befafed2d" />

### Configure Key

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/954e3773-a9c2-4a40-bba7-8291819809ac" />

* Symmetric keys never leave AWS KMS unencrypted. The key that you create will be a 256-bit secret key

### Labels

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/356b725e-1704-4da0-a6fc-725e6baac370" />


### Key Administrators

<img width="1152" height="500" alt="image" src="https://github.com/user-attachments/assets/074e7f8a-7b4f-4f94-967a-364f0f108261" />

### Key Usage

Also voclabs

## Storing an encrypted object in an S3 bucket

### Locate the already configured S3 bucket and take a look at its encryption settings

* Search > S3 > General Purpose Buckets > click the link in the name field

<img width="1148" height="374" alt="image" src="https://github.com/user-attachments/assets/e2774bb7-a129-4d73-9717-ca86779525e6" />

* Notice default encryption is enabled, when enabled new objects that are stored in the bucket are automatically encrypted

### Upload a file to the bucket and store it as encrypted 

#### Upload

<img width="1435" height="201" alt="image" src="https://github.com/user-attachments/assets/f490dbc8-d8dc-4356-b53d-4bbba382944f" />

#### Encryption config

* Expand properties 

<img width="1435" height="701" alt="image" src="https://github.com/user-attachments/assets/a578f5cd-ee31-442e-a532-5bce49b46bf9" />


### Process

<img width="1094" height="508" alt="image" src="https://github.com/user-attachments/assets/0a436ccc-b658-4e98-ada8-0c11bf0e7a2a" />

## Attempting Public Access to the Encrypted Object

### Attempt to open the image by using the S3 object URL

<img width="1434" height="421" alt="image" src="https://github.com/user-attachments/assets/16c80fa3-5cf8-47f2-998c-5153ede4eaa6" />

* You receive the following access denied error

<img width="930" height="143" alt="image" src="https://github.com/user-attachments/assets/879b0a36-746b-4b41-a662-efd66d25ae44" />

### Modify the public access permissions for the bucket



S3 > click the bucket link > Permissions > Block public access > Edit

<img width="1159" height="507" alt="image" src="https://github.com/user-attachments/assets/a75fb089-8f8f-4b04-b8a7-fdd7a272b5d6" />

### Modify the access settings for the object

S3 > click the bucket link > Permissions > Object Ownership > Edit

<img width="1150" height="626" alt="image" src="https://github.com/user-attachments/assets/f215bfc9-3fb1-4207-b7d3-aa2edaf63d7b" />

S3 > click the bucket link > Objects 

<img width="1143" height="480" alt="image" src="https://github.com/user-attachments/assets/5c4cd5c6-1983-4943-b259-649e3eb012b1" />

### Test access to the object again by using the S3 object URL

<img width="970" height="148" alt="image" src="https://github.com/user-attachments/assets/9d149993-8ff1-4b5f-93f5-44220daab035" />

Access to the object is now granted to the public internet (through the object URL); however, because the image is encrypted, you are still not able to view it

## Attempting signed access to the encrypted object

S3 > click the bucket link > Objects > clock.png > Open

### Take a look at the URL

`https://c195072a5007712l13906611t1w54399062655-imagebucket-aln2akt6hq2p.s3.us-east-1.amazonaws.com/Clock%20667x448.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAX5KC6HD6DOYGTMIL%2F20260223%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20260223T003341Z&X-Amz-Expires=300&X-Amz-Security-`

* You can see the encrypted credentials

### Process

<img width="1009" height="637" alt="image" src="https://github.com/user-attachments/assets/848dcc98-8782-418a-928c-777bb00f43de" />

## Monitoring AWS KMS activity by using CloudTrail

You will access the CloudTrail event history to find events that are related to your encryption operations. The CloudTrail audit log functionality provides an important security feature, and it's a good idea to monitor how AWS KMS keys are used in your account

### Access the CloudTrail event history

Search > CloudTrail > Event History

<img width="1451" height="668" alt="image" src="https://github.com/user-attachments/assets/c6d0582f-f04a-47fb-a999-ff2457b094fe" />


### Filter the event history to display only events that the AWS KMS service reported

<img width="1435" height="648" alt="image" src="https://github.com/user-attachments/assets/d0663bbb-1413-49ba-8892-78d7fd7e32bc" />

### Analyze the GenerateDataKey event

Analysis: This event was generated when you requested to upload the clock.png file to Amazon S3. Your action prompted AWS KMS to generate a new data key. If you go to the AWS KMS console and look at the key ID of the AWS KMS key that you created in task 1, you will find that it matches the keyId in the event record. Notice also that the event specifies the ARN of the object that Amazon S3 planned to encrypt with the data key, after it received the data key from AWS KMS. The event details also list the identity (principleId) of the user or role who made the request.

### Analyze the Decrypt event

his event was generated when you successfully opened the clock.png file from the Amazon S3 console. Notice that the record again details who made the request, which AWS KMS key provided the unencrypted data key back to Amazon S3, and which S3 object was decrypted with the plaintext data key.

## Encrypting the root volume of an existing EC2 instance

### Process

<img width="757" height="598" alt="image" src="https://github.com/user-attachments/assets/fc94ae56-c905-4605-83c5-93eb7d5b1057" />


### Create a snapshot of the root EBS volume of the existing EC2 instance

* Stop the instance 

EC2 > Instances > LabInstance > Storage > Block Devices > click the link

<img width="1227" height="406" alt="image" src="https://github.com/user-attachments/assets/71fe35c8-bb64-456a-b9e9-e83a30d5e76b" />

<img width="1444" height="674" alt="image" src="https://github.com/user-attachments/assets/4680f05c-83b3-4bab-8ef1-8b0d08770231" />

### Create an encrypted volume from the unencrypted snapshot

<img width="235" height="782" alt="image" src="https://github.com/user-attachments/assets/dca33c75-9896-4648-bac3-ff0ba821043a" />

<img width="1226" height="212" alt="image" src="https://github.com/user-attachments/assets/8c18fdce-d79c-4bc2-8613-c25d40d46818" />

#### Volume settings 

<img width="821" height="148" alt="image" src="https://github.com/user-attachments/assets/6eb90acd-4b86-4aec-8728-2254ffdaeaa7" />

### Label the Volumes

Elastic Box Store > Volumes

<img width="1220" height="183" alt="image" src="https://github.com/user-attachments/assets/b0e710ea-cc2d-45dc-bf44-5abd638d1262" />

### Swap the root volume that the EC2 instance uses

#### Old Volume

<img width="1221" height="393" alt="image" src="https://github.com/user-attachments/assets/eac2e1b3-9a55-4115-8323-b6d2cf8fbfc0" />

#### New Volume

<img width="1226" height="227" alt="image" src="https://github.com/user-attachments/assets/adefa1b0-9bd7-4c8b-9165-272ffb80dd98" />

<img width="1443" height="534" alt="image" src="https://github.com/user-attachments/assets/8b23d622-fcf7-4afa-aad8-d01e91245858" />

## Disabling the encryption key and observing the effects

### Disable the AWS KMS key that you used to encrypt the S3 object and EBS volume

KMS > Customer Managed Keys

<img width="1177" height="233" alt="image" src="https://github.com/user-attachments/assets/9b7cfc35-fb02-4e35-af87-a373ee19034b" />

### Try to start the EC2 instance

It will quickly fail to start and the instance state will change from Pending to Stopped again




