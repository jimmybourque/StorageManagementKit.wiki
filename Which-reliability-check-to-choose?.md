## SmkCopy utility

This argument can only be considered when the source is set to 'local' (```/src=local```)

```
Use the argument /Check=[level]
```

You can choose the appropriate check level considering of the impact and reliability.
3 levels of check level are supported. Each one has advantages and disadvantages. You have to consider each scenario before choosing the level you want.

## Scenarios

| Check | Scenario | Advantage  | Disadvantage  |
| :---:   | :-: | :-: | :-: |
| ArchiveFlag | You use the utility to make a backup of your files at the end of each day. You're the only one who can synchronize your files with the destination repository. The archive flag of the system file can be used. | Local detection is enough. Very fast to complete the task | Possible file inconsistencies if another person updates the destination from another source. You can avoid this issue if you only have one source and one destination. |
| LocalMD5 (default) | You cannot trust the archive flag of the system file because another system could reset the flag without your control. Best for strong comparison with small files. The only files uploaded to the destination are ones that don't match with the local hive.| An MD5 hash value is calculated for each file to ensure a local comparison.| Big files will take more time to complete the synchronization. |
| RemoteMD5 | You have multiple sources that can change the destination. Or, you have a doubt that the destination has an inconsistency with the source repository. The only files uploaded to the destination are ones that don't match with the remote MD5 value.| You're sure that your files are uploaded to the destination event if you haven't modified the local file.| After synchronization, you are sure that your source is a mirror of your destination. | This check level can take a long time to complete |

## How it works?

### When you choose the argument /Check=ArchiveFlag
![Archive Flag Sequence](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/Sequence-Check-ArchiveFlag.png)

### When you choose the argument /Check=LocalMD5
![Local MD5 Sequence](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/Sequence-Check-LocalMD5.png)

### When you choose the argument /Check=RemoteMD5
![Remote MD5 Sequence](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/Sequence-Check-RemoteMD5.png)
