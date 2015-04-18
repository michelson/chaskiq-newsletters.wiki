#SNS configuration

Amazon Simple Notification Service (SNS) is a push messaging service that makes it simple & cost-effective to push to mobile devices & distributed services.

When you send an email through AMZ SES , you can configure the notications of complaints & bounces with AMZ SNS (by default it will send an email with the bounces). Chaskiq manages that in order to get the metrics of bounces and spam for your campaigns. Also when spam is detected Chaskiq with handle the unsubscription automatically, so I will not send again to those recipients.

To configure this you have to tell SES that you want to use AMZ SNS notifications:

### 1) Click on edit configuration 
![](http://cl.ly/ah8g/Image%202015-04-18%20at%202.29.28%20AM.png)

### 2) Select SNS topic (or create a new SNS topic - see point 4):

![](http://cl.ly/ahCa/Image%202015-04-18%20at%202.30.03%20AM.png)

### 3) Create a new SNS topic to use later on SES configuration:

![](http://cl.ly/ahUQ/Image%202015-04-18%20at%202.34.14%20AM.png)

### 4) subscribe to topic with hook

when you are ready with the SNS topic you have to subscribe to that SNS topic and set up an url endpoint to receive the messages, that url will be your `domain.com/hooks ` note the /hooks path , if you have Chaskiq mounted as not root path , like `yourapp.com/chaskiq/` , then the url will be `yourapp.com/chaskiq/hooks`.
When you do that amazon will try to verify the endpoint instanly.
