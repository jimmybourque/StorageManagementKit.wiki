The recover utility gives you a way to restore a file stored in a bucket. If you enable the object versioning in your bucket configuration you will be able to recover a specific version. Operations are securely done because, the object must be encrypted in the cloud storage service and only decrypted on the client-side.

## Architecture

The "Recover" utility has a simple architecture :

1. You have a bucket located in a cloud storage
1. You have identified the object name to be recovered; it's the path and the file name
1. The transformation is built-in set to decrypt the file
1. You have provided where the file must be recovered

![Recover flow from bucket](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkRecoverOrganicArchitecture.png) 

You can use this utility to recover a local deleted file or an old version of a modified file. By using the command line arguments, you can choose the source and where the file must be restored.


Use the command line to get the detailed help file
```
> dotnet SmkRecover.dll ?
```

## Strategies

### Scenario 1 - Using Google Cloud Storage
![Flow local to GCS](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkRecoverFlowFromGCS.png) 
```
> dotnet SmkRecover.dll /src=gcs /srcpath=my-bucket /srcfile=folder1/file1.txt /dstapikey=my_auth.json /cryptokey=my_key.dat /dstfile=C:\Temp\file1.txt
```

### Scenario 2 - Using Amazon S3
![Flow local to GCS](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkRecoverFlowFromS3.png) 
```
> dotnet SmkRecover.dll /src=s3 /srcpath=my-bucket /srcfile=folder1/file1.txt /dstapikey=my_auth.json /cryptokey=my_key.dat /dstfile=C:\Temp\file1.txt
```

## Example
![Run sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkRecoverRunSample1.png) 
