The copy utility is allowing you to move the content from a file storage to another one. Which this tool, you can backup your files from an on-premise file server or from a personal computer to a cloud based storage solution and vice-versa. Operations are securely done without storing any non secured file. Files can be securely stored with a client-side encryption.

Use the command line to get the detailed help file
```
> dotnet SmkKeyGen.dll ?
```

## Example
![Run sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkCopyRunSample1.png) 

## Please note this..
1. A folder named .smk-hive will be created. If you delete it, the copy utility will copy all files on the next run and recreate it. Don't delete it!
2. If you create a folder _smk-bin at the root of the folder, it will be ignored by the copy process. This folder can be used to stored the Storage Management Kit bins and logs files.

![Folder sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/FolderSample.png) 