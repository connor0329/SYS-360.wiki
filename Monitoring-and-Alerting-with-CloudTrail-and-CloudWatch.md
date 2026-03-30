# Lab

## Creating a CloudTrail trail with CloudWatch Logs enabled

**AWS CloudTrail** is a service that records API activity and events across your AWS account, giving you a complete audit history of who did what, when, and from where  
 
**A CloudTrail Trail** is a specific configuration you create that defines where and how those recorded events are stored — essentially a rule that says "capture these events and deliver them to this S3 bucket (and optionally CloudWatch Logs)."    

**CloudTrail Logs** are the actual JSON log files that get delivered to your S3 bucket by a trail, containing the detailed event records (timestamps, user identity, source IP, API call made, request/response details, etc.).