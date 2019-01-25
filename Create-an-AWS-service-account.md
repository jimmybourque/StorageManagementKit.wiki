This tutorial explains how to create a service account with AWS

Create an account on [Amazon](https://aws.amazon.com/free). By creating your first account, you will have access to free resources. You must use your credit card to complete the registration. Be careful, a lot of resources are not free.

a) Access the service account section

Click on the services link, and type ```IAM``` to access the user and policies section.

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreateAccountService1.png)

b) Create a service account

At the left, click on ```Users``` and then, on ```Add user```.

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreateAccountService2.png) 

c) Define the user name and select the option ```Programmatic access```

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreateAccountService3.png) 

Then, click on ```Next: permission```

d) Attach the existing policy you have [created](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-an-AWS-policy-to-access-a-bucket)

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreateAccountService4.png) 

1. Then, click on ```Next: Tags```
1. Then, click on ```Next: Review```
1. Then, click on ```Create user```

e) AWS has generated an API key

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreateAccountService5.png) 

1. Keep these values now!
1. Then, click on ```Close```

f) Create a json file with this payload

Replace the data with your values

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreateAccountService6.png) 

To define the region, you need to fill the value in according to the bucket location and the matching value.

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreateAccountServiceRegion.png) 

This file will be used for both command arguments ```/SrcApiKey``` or ```/DstApiKey```.

g) Your user is created

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreateAccountService7.png) 

