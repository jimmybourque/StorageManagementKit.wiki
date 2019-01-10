This tutorial explains how to create a bucket with GCP and to configure the security access

A Google Cloud Platform bucket must have a global unique name for all existing ones.

a) Access to the bucket section

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/GCP_CreateBucket1.png)

b) Create a new bucket

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/GCP_CreateBucket2.png)

c) Provided a global unique name

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/GCP_CreateBucket3.png)

d) Authorize the service account to access the bucket

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/GCP_CreateBucket4.png)

e) Click on ```Add members```

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/GCP_CreateBucket5.png)

f) Add the service account you have created and set the role ```Storage Object Admin```

![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/GCP_CreateBucket6.png)

Click on the button ```Add```

Now, your service account has a read/write access to the bucket.