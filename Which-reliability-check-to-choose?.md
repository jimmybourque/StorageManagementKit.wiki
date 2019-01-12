## SmkCopy utility

This argument can only be considered when the source is set to 'local' (```/src=local```)

```
Use the argument /Check=[level]
```

You can choose the appropriate check level in consideration of the impact and reliability.
3 levels of check level is supported. Each one has advantages and disadvantages. You have to consider each scenario before to choose the level you want.

## Scenarios

| Check | Scenario | Advantage  | Disadvantage  |
| :---:   | :-: | :-: | :-: |
| ArchiveFlag | You use the utility to backup your files each end of the day. You're the only one to synchronize your files with the destination repository. The archive flag of the system file can be used. | Local detection is enough. Very fast to complete the task | Possible file inconsistencies if another person updates the destination from another source. You can avoid this issue if you only have one source and one destination. |
| LocalMD5 (default) | You can not trust the archive flag of the system file because another system could reset the flag without your control. Best for strong comparison with small files. Only files that don't match with the local hive will be uploaded to the destination.| An MD5 hash value is calculated for each file to ensure a local comparison.| Big files will take more time to complete the synchronization. |
| RemoteMD5 | You have multiple sources that can change the destination. Or, you have a doubt that the destination has an inconsistency with the source repository. Only local files that don't match with the local hive or the destination will be uploaded to the destination.| You're sure that your files are uploaded to the destination. This, even if you have not modified the local file.| After a synchronization, you are sure that your source is a mirror of your destination. | This check level can take a long time to complete |

## How it works?

### When you choose the argument /Check=ArchiveFlag
![Archive Flag Sequence](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/Sequence-Check-ArchiveFlag.png)

### When you choose the argument /Check=LocalMD5
![Local MD5 Sequence](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/Sequence-Check-LocalMD5.png)

### When you choose the argument /Check=RemoteMD5
![Remote MD5 Sequence](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/Sequence-Check-RemoteMD5.png)
