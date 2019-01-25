This tutorial explains how to create a storage account with Azure Blob Storage.

An Azure Storage account must have a global unique name for all existing ones.

a) Go to the storage accounts section

Then, click on ```+Add```

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage1.png)

b) Blob Storage configuration

1. Define a global unique name for your storage account.
1. Choose the data center location where the files will be stored.
1. Using the cool access tier is a good choice for a backup strategy. Read the [documentation](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blob-storage-tiers) to find the appropriate access tier for that scenario.
1. Click on ```Review + Create```

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage2.png)

c) Create the storage after the validation

Click on ```Create```

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage3.png)

d) The storage is now created

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage4.png)

e) Create the blob storage inside the storage account

1. At the left, activate the ```Blobs``` section
1. Click on ```+Container```
1. Specify the blob name
1. Click on ```Create```

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage5.png)

e) The blob is now created

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage6.png)

f) Enable the soft delete

It is recommended to enable the ```soft delete``` feature. You will be able to recover any deleted file by mistake.

Click on ```Enabled``` and ```Save```.

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage7.png)

g) Retrieve the connection string of your storage account

The copy utility will need the connection string to connect your blob.

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage8.png)

h) Create a json file with this payload

Write your connection string as follow:

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage9.png)

This file will be used for both command arguments ```/SrcApiKey``` or ```/DstApiKey```.