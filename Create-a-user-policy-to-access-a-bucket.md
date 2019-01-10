This tutorial explains how to create a service account with AWS

Create an account on [Amazon](https://aws.amazon.com/free). By creating your first account, you will have access to free resources. You must use your credit card to complete the registration. Be careful, a lot of resources are not free.

a) After you created your account, access the service account section:

Click on the services link, and type ```IAM``` to access the user and policies section.

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy1.png)

b) Create a service account

At the left, click on ```Policies``` and then, on the ```Create policy```.

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy2.png) 

Then, click on ```Preview Policy```

c) Define the bucket name and select the option "All S3 actions"

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy3.png) 

Keep the service account ID. You will need this one to configure the bucket access.

d) Define the ARNs (Amazon Resource Name) 

You need to scope the access to the bucket as below;

Bucket:
![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy4.png) 

Object:
![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy5.png) 

e) The configuration should look like this

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy6.png) 

f) Define the policy name

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy7.png) 

g) You can find your policy by filling its name in the filter box

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/AWS_CreatePolicy8.png) 

