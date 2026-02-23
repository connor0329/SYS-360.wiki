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

S3 > click the bucket link > Objects 





