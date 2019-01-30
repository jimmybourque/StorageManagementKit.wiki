## Storage Management Kit

The storage software kit allows you to move the content between many storage files. It can recover specific files from the an encrypted backup. The kit is designed to ensure a secure way to manage your backup. You keep the encryption key by your side; never in the cloud. Your files are never sent to a cloud service without being encrypted. Then, if your cloud service account is hacked, your files would not be exposed in an understandable text.

The kit integrates the cloud services of _Google_, _Azure_ and _Amazon_. The organic architecture does not allow you to add a non-supported source or destination yet.

To compile the source code, you must install .Net Core 2.1 or, download the [last release](https://github.com/jimmybourque/StorageManagementKit/releases)

## Integrations

Tools included in this kit support these cloud storage services :

1. [Google Cloud Storage](https://cloud.google.com/storage) by using buckets
2. [Amazon S3](https://aws.amazon.com/s3/) by using buckets
3. [Azure Blob Storage](https://azure.microsoft.com/en-ca/services/storage/blobs) by using containers

## Tools

1. [SmkKeyGen](https://github.com/jimmybourque/StorageManagementKit/wiki/SmkKeyGen-utility)
1. [SmkCopy](https://github.com/jimmybourque/StorageManagementKit/wiki/SmkCopy-utility)
1. [SmkRecover](https://github.com/jimmybourque/StorageManagementKit/wiki/SmkRecover-utility)


## You're a developer?

You can write your own source and destination repositories by implementing the ```IRepositorySource```, ```IRepositoryDestination``` or other interfaces. In that way, you can pull new classes to improve this open source project.