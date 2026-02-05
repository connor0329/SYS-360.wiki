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

`--filter`: Use the syntax `"Name=attribute-name,Values=value1,value2"` to filter results, where the attribute name comes from AWS documentation (like "instance-state-name" or "tag:Name"). You can add multiple filters by repeating the --filters flag or separating them with spaces.

`--query`: Use JMESPath syntax to navigate the JSON structure, like `"Reservations[*].Instances[*].InstanceId"` where `[*]` means "all items in this array" and dots navigate into nested objects. You're specifying the exact path through the JSON to extract just the data you want.