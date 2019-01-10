## Storage Management Kit

The storage software kit allows you to move the content from a storage to another one. Which this kit, you can backup your files from an on-premise file server or from a personal computer to a cloud based storage solution. All the operations are securely done without storing any non secured file. Files can be securely stored with a client-side encryption.

To compile the source code, you must install .Net Core 2.0

## Architecture

The "Copy" utility has a flexible architecture :

1. You have a repository like as a folder or a bucket located in a cloud storage
1. The source is now identified
1. Determines if you want to encrypt of decrypt objects into the source
1. You have a repository located in a folder or a cloud storage


![Flow local to GCS](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/OrganicArchitecture.png) 

By example, you can use this kit for a backup strategy solution or a file server synchronization tool. Otherwise, you could use it to recover a backup from the a cloud storage. By using the command line switches, you can choose the source, the transformation and the destination as you need.


Use the command line to get the detailed help file
```
> dotnet StorageManagementKit.Copy.dll ?
```

### Preparation - Generate a 3-DES key

This file key must be stored in a safe place. It will be used to encrypt and decrypt files into a storage directory of cloud service. IF YOU LOST IT! YOUR LOST YOUR ABILITY TO DECRYPT YOUR FILES!

```
dotnet StorageManagementKit.Copy.dll /NewKey=my_key.dat
```

## Strategies

### Scenario 1 - Using Google Cloud Storage
![Flow local to GCS](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/FlowLocalToGCS.png) 
```
> dotnet StorageManagementKit.Copy.dll /src=local /srcpath=E:\ /dst=gcs /dstpath=my-bucket-name /dstapikey=my_auth.json /transform=secure /cryptokey=my_key.dat
```
To store your files in GCP, create a [service account](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-a-GCP-service-account) and authorize it to your [bucket](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-a-GCP-bucket) to generate your file ```my_auth.json``` by using the copy utility.

### Scenario 2 - Using Google Cloud Storage
![Flow GCS to local](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/FlowGCSToLocal.png) 
```
dotnet StorageManagementKit.Copy.dll /src=gcs /srcpath=my-bucket-name /srcapikey=my_auth.json /dst=local /dstpath=E:\ /transform=unsecure /cryptokey=my_key.dat`
```


### Scenario 3 - Using Local Storage
![Flow local to local](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/FlowLocalToLocal.png) 
```
dotnet StorageManagementKit.Copy.dll /src=local /srcpath=D:\ /dst=local /dstpath=E:\ /transform=secure /cryptokey=my_key.dat`
```
A folder named .smk-hive will be created. If you delete it, the copy utility will copy all files on the next run.


### Scenario 4 - Using Amazon S3
![Flow local to S3](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/FlowLocalToS3.png) 
```
dotnet StorageManagementKit.Copy.dll /src=local /srcpath=D:\ /dst=s3 /dstpath=my-bucket-name /dstapikey=my_api_key_file /transform=secure /cryptokey=my_key.dat`
```

To store your files in AWS, create a [bucket](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-an-S3-bucket) and create a [service account](https://github.com/jimmybourque/StorageManagementKit/wiki/Create-an-AWS-service-account) to generate your file ```my_auth.json``` to access your bucket by using the copy utility.

## Example
![Run sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/RunSample1.png) 

## Please note this..
1. A folder named .smk-hive will be created. If you delete it, the copy utility will copy all files on the next run and recreate it. Don't delete it!
2. If you create a folder _smk-bin at the root of the folder, it will be ignored by the copy process. This folder can be used to stored the Storage Management Kit bins and logs files.

![Folder sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/FolderSample.png) 