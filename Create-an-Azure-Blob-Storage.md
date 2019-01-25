This tutorial explains how to create a storage account with Azure Blob Storage.

An Azure Storage account must have a global unique name for all existing ones.

a) Go to the storage accounts section

Then, click on the ```+Add``` button

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage1.png)

b) Blob Storage configuration

1. Define a global unique name for you storage account.
1. Choose the location where the files will be stored.
1. Using the cool access tier is a good choice for a backup strategy. Read the [documentation](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blob-storage-tiers) to find the appropriate access tier for you.
1. Click on ```Review + Create```

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage2.png)

c) Create the storage after the validation

Click on the button ```Create```

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage3.png)

d) The storage is now created

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage4.png)

e) Create the blob storage

1. At the left, activate the ```Blobs``` section
1. Click on the ```+Container``` button
1. Specify the blob name
1. Click on the ```Create```button

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage5.png)

e) The blob is now created

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage6.png)

f) Activate the soft delete

It is recommended to enabled the ``soft delete``` feature.
You will be able to recover a deleted file by mistake.

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage7.png)

g) Retrieve the connection string of your storage account

The copy utility will need the connection string to connect your blob.

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage8.png)

h) Create a json file with this payload

Replace the data with your connection string

> ![](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/ABS_CreateBlobStorage9.png)