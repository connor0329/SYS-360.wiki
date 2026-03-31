# Lab

## Creating a CloudTrail trail with CloudWatch Logs enabled

**AWS CloudTrail** is a service that records API activity and events across your AWS account, giving you a complete audit history of who did what, when, and from where  
 
**A CloudTrail Trail** is a specific configuration you create that defines where and how those recorded events are stored — essentially a rule that says "capture these events and deliver them to this S3 bucket (and optionally CloudWatch Logs)."    

**CloudTrail Logs** are the actual JSON log files that get delivered to your S3 bucket by a trail, containing the detailed event records (timestamps, user identity, source IP, API call made, request/response details, etc.).

### Creation of the CloudTrail

Search > CloudTrail > Trails > Create Trail

#### Tail attributes

<img width="1080" height="549" alt="image" src="https://github.com/user-attachments/assets/0e3d1fb5-ce05-4708-be53-31dddb055c95" />

<img width="1072" height="436" alt="image" src="https://github.com/user-attachments/assets/ae56946d-e5f7-4490-ac66-3c47a010cffb" />

#### Log Events

<img width="1085" height="570" alt="image" src="https://github.com/user-attachments/assets/07d8cbe8-6376-4d48-b5c5-2816fa41e45e" />


## Creating an SNS topic and subscribing to it

Amazon SNS is a fully managed messaging service for both application-to-application (A2A) and application-to-person (A2P) communication. The A2P functionality provides the ability to send messages to users at scale through SMS, mobile push, and email

### Creation

Search > Simple Notification Service > Create Topic

#### Details

<img width="1310" height="363" alt="image" src="https://github.com/user-attachments/assets/9f6db1eb-007f-4ce1-92fe-43d48c905f8f" />

#### Access Policy 

<img width="1297" height="498" alt="image" src="https://github.com/user-attachments/assets/a87a56c3-3db0-41ef-b194-d01a787070c6" />

### Create an email subscription to the SNS topic

**Create Subscription**

<img width="1315" height="349" alt="image" src="https://github.com/user-attachments/assets/7af02dbc-e76a-49bf-ac92-7d9ec6a3bbfb" />

## Creating an EventBridge rule to monitor security groups

Search > Amazon EventBridge > Create rule (EventBridge Rule with event pattern)

The rule will notice whenever inbound rule changes are made to a new or existing security group in the same Region in your AWS account. Whenever the rule conditions are met, the rule will publish a message to the SNS topic that you created.

### Configure 

<img width="1156" height="641" alt="image" src="https://github.com/user-attachments/assets/3a84d121-f17b-4ef9-8dcc-c3dddd4598e5" />

### Build

#### Triggering Events

Select Triggering Events > Event Pattern

<img width="1147" height="576" alt="image" src="https://github.com/user-attachments/assets/8e6ad20e-437e-41a3-b424-b4dcc4c6ae3f" />

#### Targets 

Drag and drop SNS Topic into Targets

<img width="1159" height="263" alt="image" src="https://github.com/user-attachments/assets/c5d8ea2a-f0af-4eab-85eb-6d1da794f7c4" />

##### Input Transformation



