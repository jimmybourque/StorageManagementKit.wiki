The utility must be used once time to generate your private 3-DES encryption key. Tools included in this kit will use your key file to encrypt or to decrypt your files in according to the operation you need.

Use the command line to get the detailed help
```
> dotnet smkkeygen.dll ?
```

## Example

```
dotnet smkkeygen.dll /file=C:\temp\mykey.key
```

![Run sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/SmkKeyGenRunSample1.png) 

## Please note this..
1. IF YOU LOST YOUR KEY FILE, YOU LOST YOUR SECURED FILES!
1. Your key file is the only way you have to decrypt your personal files.
1. Keep your key file in a secure location. Never expose your file to anyone. It is suggested to print out the file and to keep it in a safe location. If you want to keep your key file into the local directory that will be copied, stored it into the ```_smk-bin``` folder

![Folder sample](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/FolderSample.png) 

Now, it's the time to [copy](https://github.com/jimmybourque/StorageManagementKit/wiki/SmkCopy-utility) your first backup!