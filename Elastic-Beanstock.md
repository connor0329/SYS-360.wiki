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

I'm using this link https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/samples/tomcat.zip


