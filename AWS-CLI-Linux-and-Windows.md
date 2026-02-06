# Lab


## Windows and Linux

Refer to [[AWS with CLI]] for reference on how to set up an Instance via CLI

### Windows

```bash
aws ec2 run-instances --image-id ami-06b5375e3af24939c --count 1 --instance-type t3.micro --key-name "SYS360 First EC2 Instance Key Pair" --security-groups Connor_SG_USnorth --region us-east-1
```

### Linux

```bash
aws ec2 run-instances --image-id ami-0532be01f26a3de55 --count 1 --instance-type t3.micro --key-name "SYS360 First EC2 Instance Key Pair" --security-groups Connor_SG_USnorth --region us-east-1
```

## Query specific information on Instances from CLI

Refer to [AWS CLI Documentation](#https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html)

### Output the instance-ids of running instances

```bash
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].InstanceId"
```

<img width="1186" height="118" alt="image" src="https://github.com/user-attachments/assets/03aea736-b4e1-4ee4-b5e2-6ad438301e1f" />

`--filter`: Use the syntax `"Name=attribute-name,Values=value1,value2"` to filter results, where the attribute name comes from AWS documentation (like "instance-state-name" or "tag:Name"). You can add multiple filters by repeating the --filters flag or separating them with spaces.

`--query`: Use JMESPath syntax to navigate the JSON structure, like `"Reservations[*].Instances[*].InstanceId"` where `[*]` means "all items in this array" and dots navigate into nested objects. You're specifying the exact path through the JSON to extract just the data you want.

### Output the instance-ids and public IP address of running instances 

```bash
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].[InstanceId,PublicIpAddress]"
```

<img width="1314" height="185" alt="image" src="https://github.com/user-attachments/assets/b6cc2893-d111-4ff8-af4b-9df37451681f" />

### Output the instance-ids and public IP address of only Windows, running instances 

```bash
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" "Name=platform,Values=windows" --query "Reservations[*].Instances[*].[InstanceId,PublicIpAddress]"
```

<img width="1455" height="115" alt="image" src="https://github.com/user-attachments/assets/415b7973-7623-4fdf-93b4-895cad8f63e1" />


## Use RDP to Connect to your Windows Instance

### Get the Admin Password

#### Select Connect from your Windows Instance on the dashboard 

<img width="1228" height="520" alt="image" src="https://github.com/user-attachments/assets/ba033b8e-7c27-4480-9d99-849c3b0b4d96" />

#### In the RDP Client tab select "Get Password"

<img width="1430" height="695" alt="image" src="https://github.com/user-attachments/assets/7c0eb912-b631-4425-bad6-d9e3903a6805" />

#### Upload your Private Key

<img width="737" height="344" alt="image" src="https://github.com/user-attachments/assets/cc5d3305-3774-417e-91ce-d958a8778f8c" />

* Click Decrypt Password

### Note the Public IP address

<img width="1151" height="277" alt="image" src="https://github.com/user-attachments/assets/4fbb4eec-d7fe-4a49-b4a9-b9802395765a" />

### Connect Using Windows Remote Desktop

#### ADD PC

Click the `+` icon in devices > Add PC

**Configure as such**

<img width="474" height="537" alt="image" src="https://github.com/user-attachments/assets/91b845d2-bb53-4c25-9c02-2a0dd9e6749c" />

<img width="443" height="236" alt="image" src="https://github.com/user-attachments/assets/ce5eb5cc-7af7-4fb5-9bae-56920cdf5399" />

#### Expected Output 

<img width="473" height="331" alt="image" src="https://github.com/user-attachments/assets/ced6136b-a713-4bab-bb70-4d327e7184c6" />

### Edit your Inbound Rules for your Security Group to allowd RDP (port 3389)

<img width="1409" height="107" alt="image" src="https://github.com/user-attachments/assets/04ea037a-3a58-4956-a803-7272f370902c" />
