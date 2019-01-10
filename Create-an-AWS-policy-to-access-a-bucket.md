This tutorial explains how to create a user policy with AWS

Create an account on [Amazon](https://aws.amazon.com/free). By creating your first account, you will have access to free resources. You must use your credit card to complete the registration. Be careful, a lot of resources are not free.

a) Access the service account section

Click on the services link, and type ```IAM``` to access the user and policies section.

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy1.png)

b) Create a service account

At the left, click on ```Policies``` and then, on the ```Create policy```.

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy2.png) 

c) Define the services ```S3``` and select the option ```All S3 actions```

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy3.png) 

d) Define the ARNs (Amazon Resource Name) 

You need to scope the access for a specific resource as below (the bucket)

Bucket:

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy4.png) 

Object:

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy5.png) 

e) The configuration should look like this

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy6.png) 

Then, click on the ```Preview Policy```

f) Define the policy name

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy7.png) 

Then, click on the```Create policy```

g) You can find your policy by filling its name in the filter box

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy8.png) 

h) It's the time to create your [service account](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-an-AWS-service-account)