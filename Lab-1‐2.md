# Lab


## Create a Key Pair

AWS uses public-key cryptography to secure the login information for your instance. A Linux instance has no password; you use a key pair to log in to your instance securely. You specify the name of the key pair when you launch your instance, then provide the private key when you log in using SSH


Navigate to the Amazon EC2 Console from the AWS Console

<img width="1410" height="706" alt="image" src="https://github.com/user-attachments/assets/f2ce60b8-cfc8-425e-b996-f193efe307da" />

In the navigation pane, choose Key Pairs

<img width="763" height="279" alt="image" src="https://github.com/user-attachments/assets/e2bb1b02-947c-4b78-91de-2587c7b30011" />

Choose Create key pair

<img width="1173" height="256" alt="image" src="https://github.com/user-attachments/assets/8d2a77c9-fbba-4e41-9d82-20efbe8ff7ed" />

For Name, enter a descriptive name for the key pair

<img width="1075" height="136" alt="image" src="https://github.com/user-attachments/assets/b9623899-d4e0-4cf1-bb70-27b784d7e965" />

* Amazon EC2 associates the public key with the name that you specify as the key name
* A key name can include up to 255 ASCII characters but, it can’t include leading or trailing spaces.

For File format, choose the `.pem` format in to save the private key

<img width="279" height="117" alt="image" src="https://github.com/user-attachments/assets/d2bc3d27-5843-47cf-87bf-6e433f3887e0" />

* To save the private key in a format that can be used with OpenSSH, choose `.pem` (perfect for mac)

Create Key Pair

<img width="272" height="70" alt="image" src="https://github.com/user-attachments/assets/240cd840-0ab2-4e87-bb91-db440225f14a" />

Use the following command to set the permissions of your private key file so that only you can read it

`chmod 400 "EC2 Key Pair SYS360.pem"`


## Create a security group

Security groups act as a firewall for associated instances, controlling both inbound and outbound traffic at the instance level. We will add rules to a security group that enable us to connect to our instance from our own IP address using SSH. You can also add rules that allow inbound and outbound HTTP and HTTPS access from anywhere.

In the navigation pane, choose Security Groups

<img width="762" height="276" alt="image" src="https://github.com/user-attachments/assets/2791447c-7976-439b-b571-e0c0c6357f12" />

Choose Create security group

<img width="1172" height="211" alt="image" src="https://github.com/user-attachments/assets/ab278b09-e22a-45a9-8295-b3177ab29a1e" />

Enter a name for the new security group and a description

<img width="623" height="199" alt="image" src="https://github.com/user-attachments/assets/ea76f34d-3c7e-409d-aaed-abcf9257c5ba" />

In the VPC list, select your default VPC for the Region

<img width="614" height="149" alt="image" src="https://github.com/user-attachments/assets/3d7102a9-f995-4cfb-81e8-41d16c23d618" />

In the Inbound rules section, create the following rules (choose Add rule for each new rule):

* Choose HTTP from the Type list, and make sure that Source is set to Anywhere

* Choose HTTPS from the Type list, and make sure that Source is set to Anywhere 

* Choose SSH from the Type list. In the Source box, choose My IP to automatically populate the field with the public IPv4 address of your local computer

<img width="1384" height="325" alt="image" src="https://github.com/user-attachments/assets/c97b5660-8ee5-44bf-b03a-fde5b4b5c1c1" />

Choose Create security group

<img width="1403" height="310" alt="image" src="https://github.com/user-attachments/assets/8c7adccf-4716-4f8f-9dd1-e20689f2559f" />







