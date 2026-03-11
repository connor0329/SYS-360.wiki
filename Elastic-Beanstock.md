# Lab

AWS Elastic Beanstalk lets you deploy a web app on Amazon's infrastructure without having to configure everything yourself. Normally, running an app on AWS means deciding which servers to use, setting up load balancing to distribute traffic, and configuring auto-scaling so new servers spin up under heavy load — Beanstalk just does all of that for you the moment you upload your code. What makes it distinct is that all those resources still live in your AWS account and you can go in and change them manually, unlike platforms like Heroku where the infrastructure is almost completely hidden. The tradeoff is that it works well for straightforward apps, but the more complex your setup gets, the more its default configurations start getting in the way — which is why teams often move on to managing their infrastructure directly as they grow.

## Access the Elastic Beanstalk environment

Search > Elastic Beanstock

<img width="1430" height="204" alt="image" src="https://github.com/user-attachments/assets/9ce182a8-bc6a-4d6d-a091-6d7fbe85e6a8" />

### Selecting the environment 

<img width="1236" height="802" alt="image" src="https://github.com/user-attachments/assets/6487257e-8376-449a-910b-f32c314d093b" />

### Test the environment

#### Select this 

<img width="1236" height="229" alt="image" src="https://github.com/user-attachments/assets/e6e55c2f-f2ff-448a-9eda-ee1ed917d083" />

#### Expected 404 error

<img width="660" height="131" alt="image" src="https://github.com/user-attachments/assets/0ed00133-4a01-41aa-a4e2-2d1471810127" />

You should see that it displays an HTTP Status 404 - Not Found message, because this application server doesn't have an application running on it yet

## Deploy a sample application to Elastic Beanstalk

I'm using this link for my application https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/samples/tomcat.zip

### Upload and Deploying the application

<img width="1465" height="274" alt="image" src="https://github.com/user-attachments/assets/fd5e2b89-f243-4daa-abec-5c24b4eb317d" />

Choose the file attached to the link, then press Deploy

## Accessing the application

Select the same Domain link

<img width="1416" height="510" alt="image" src="https://github.com/user-attachments/assets/35e10c5d-1d1f-4639-96d1-9f838f023d21" />


## Configuration

<img width="220" height="548" alt="image" src="https://github.com/user-attachments/assets/06e824e5-f58c-43c1-9c8e-bef49c048796" />

### Instance traffic and scaling

<img width="1206" height="713" alt="image" src="https://github.com/user-attachments/assets/9ecba9bc-a0f2-48a3-8b49-9b1d92618659" />

You can see it lists the EC2 Security groups, minimum and maximum instances, and instance type details of the Amazon Elastic Compute Cloud (Amazon EC2) instances that are hosting your web application.

### Networking, database, and tags

Click edit

<img width="1223" height="603" alt="image" src="https://github.com/user-attachments/assets/37795790-fa07-48eb-b217-d1f152231911" />


Note that you could easily enable a database to this environment if you wanted to: you only need to set a few basic configurations and choose Apply

### Monitoring 

<img width="1232" height="593" alt="image" src="https://github.com/user-attachments/assets/ab1242fe-658f-471b-ae8c-d0051dd8fb20" />









