# Lab

## Linux 

Refer to [[AWS with CLI]] for reference on how to set up an Instance via CLI

```bash
aws ec2 run-instances --image-id ami-06b5375e3af24939c --count 1 --instance-type t3.micro --key-name "SYS360 First EC2 Instance Key Pair" --security-groups Connor_SG_USnorth --region us-east-1
```

