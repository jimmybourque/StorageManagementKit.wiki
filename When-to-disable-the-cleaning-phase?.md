## SmkCopy utility

The cleaning mode involve to delete all objects stored into the destination repository that no more exist from the source repository. This mechanism ensures that the destination is a real mirror with the source repository. Use it or not has advantages and disadvantages. You have to consider each scenario before to choose to disable the cleaning mode.

```
Use the argument /NoCleaning
```

## Scenarios

| Argument | Scenario | Advantage  | Disadvantage  |
| :---:   | :-: | :-: | :-: |
| no-flag (default) | You want to be sure that the source is a mirror with your destination repository. Old files into the destination that do not longer exist into the source will be deleted.| Mirror strategy is ensured | No protection for any error local deletion [1] |
| NoCleaning | Your strategy is to backup all source files into the destination. Any local deletion will be kept into the destination and not deleted | Deletion prevention ensured | If you invert the source with the destination, the synchronization will restore all deleted file into the origin. Be careful with this! |


[1] You can use the NTFS versionning to be able to recover a local file deleted by mistake. You can use the archive versionning if you use a cloud bucket solution.

# How it works?

![NoCleaning Sequence](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/NoCleaning.png)