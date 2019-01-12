The copy utility is allowing you to move the content from a file storage to another one. Which this tool, you can backup your files from an on-premise file server or from a personal computer to a cloud based storage solution and vice-versa. Operations are securely done without storing any non secured file. Files can be securely stored with a client-side encryption.

## Architecture

The "Copy" utility has a flexible architecture :

1. You have a repository like as a folder or a bucket located in a cloud storage
1. The source is now identified
1. Determines if you want to encrypt or decrypt objects into the destination
1. You have a repository located in a folder or a cloud storage


![Flow local to GCS](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkCopyOrganicArchitecture.png) 

By example, you can use this utility for a backup strategy solution or a file server synchronization tool. Otherwise, you could use it to recover a backup from the a cloud storage. By using the command line arguments, you can choose the source, the transformation and the destination as you need.


Use the command line to get the detailed help
```
> dotnet SmkCopy.dll ?
```

### Preparation - Generate a 3-DES key

This file key must be stored in a safe place. It will be used to encrypt and decrypt files into a storage directory of cloud service. IF YOU LOST IT! YOUR LOST YOUR ABILITY TO DECRYPT YOUR FILES!

```
dotnet SmkKeyGen.dll /File=my_key.dat
```

## Strategies

### Scenario 1 - Using Google Cloud Storage
![Flow local to GCS](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkCopyFlowLocalToGCS.png) 
```
> dotnet SmkCopy.dll /src=local /srcpath=E:\ /dst=gcs /dstpath=my-bucket-name /dstapikey=my_auth.json /transform=secure /cryptokey=my_key.dat
```
To store your files in GCP, create a [service account](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-a-GCP-service-account) and authorize it to your [bucket](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-a-GCP-bucket) to generate your file ```my_auth.json``` by using the copy utility.

### Scenario 2 - Using Google Cloud Storage
![Flow GCS to local](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkCopyFlowGCSToLocal.png) 
```
dotnet SmkCopy.dll /src=gcs /srcpath=my-bucket-name /srcapikey=my_auth.json /dst=local /dstpath=E:\ /transform=unsecure /cryptokey=my_key.dat`
```


### Scenario 3 - Using Local Storage
![Flow local to local](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkCopyFlowLocalToLocal.png) 
```
dotnet SmkCopy.dll /src=local /srcpath=D:\ /dst=local /dstpath=E:\ /transform=secure /cryptokey=my_key.dat`
```
A folder named .smk-hive will be created. If you delete it, the copy utility will copy all files on the next run.


### Scenario 4 - Using Amazon S3
![Flow local to S3](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkCopyFlowLocalToS3.png) 
```
dotnet SmkCopy.dll /src=local /srcpath=D:\ /dst=s3 /dstpath=my-bucket-name /dstapikey=my_api_key_file /transform=secure /cryptokey=my_key.dat`
```

To store your files in AWS, create a [bucket](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-an-S3-bucket) and create a [service account](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-an-AWS-service-account) to generate your file ```my_auth.json``` to access your bucket by using the copy utility.

## Example
![Run sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkCopyRunSample1.png) 

## Please note this..
1. A folder named .smk-hive will be created. If you delete it, the copy utility will copy all files on the next run and recreate it. Don't delete it!
1. If you create a folder _smk-bin at the root of the folder, it will be ignored by the copy process. This folder can be used to stored the Storage Management Kit bins and logs files.

![Folder sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/FolderSample.png) 

## Suggested documentation
1. [When to disable the cleaning phase?](https://github.com/jimmybourque/StorageManagementKit/wiki/When-to-disable-the-cleaning-phase%3F)
1. [Which reliability check to choose?](https://github.com/jimmybourque/StorageManagementKit/wiki/Which-reliability-check-to-choose%3F)
1. [The artifacts removing phase](https://github.com/jimmybourque/StorageManagementKit/wiki/The-artifacts-removing-phase)