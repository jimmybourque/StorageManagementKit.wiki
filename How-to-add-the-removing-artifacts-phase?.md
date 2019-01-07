## Copy utility

The utility saves all validation data into a hive. The hive is located into the folder ```.smk-hive``` at the root of the source or destination repository if you use 'local'. Instead, information's are stored as metadata for each objects stored in the cloud bucket solution.

When the source is 'local' (```/src=local```) and some files had been deleted, the information stored into the hive are not automatically deleted from the hive. This management kit is not intrusive; neither an agent, nor a service runs to detect any deletion. In fact, the user file deletion could be done with another software like as ```Windows Explorer (for Windows)```. 

Adding the argument to the command line will add an additional phase that will scan the hive and delete all no more needed information. That phase will only be applied on the source repository.

```
Use the argument /RemoveArtifacts when you run a copy
```

There is no possible artifact on any cloud bucket repositories because the validation data are bound with the object. When an object is deleted, bound data are deleted too.


## How it works?

![Remove Artifacts Sequence](https://github.com/jimmybourque/StorageManagementKit/blob/master/Doc/Images/Sequence-Check-RemoveArtifacts.png)