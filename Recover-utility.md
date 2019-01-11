The recover utility gives you a way to restore a file stored in a bucket. If you enable the object versioning in your bucket configuration you will be able to recover a specific version. Operations are securely done because, the object must be encrypted in the cloud storage service and only decrypted on the client-side.

## Architecture

The "Recover" utility has a flexible architecture :

1. You have a repository like as a folder or a bucket located in a cloud storage
1. The source is now identified
1. Determines if you want to encrypt of decrypt objects into the source
1. You have a repository located in a folder or a cloud storage


![Recover flow from bucket](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/RecoverOrganicArchitecture.png) 
