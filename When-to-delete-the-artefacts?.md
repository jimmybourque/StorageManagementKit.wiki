## Copy utility

The utility saves all validation data into a hive. The hive is located into the folder ```.smk-hive``` at the root of the source or destination repository if you use 'local'. Instead, informations are stored as metadata of each objects stored in the cloud bucket solution.

When the source is 'local' (```/src=local```) and a file is deleted, the validation data are not automatically deleted from the hive for a performance reason. Adding the argument to the command line will add an additional phase that will scan the hive and delete all no more needed information. That phase will only be applied on the source repository.

```
Use the argument /CleanArtefacts
```

There is no possible artifact on any cloud bucket repositories because the validation data are bound with the object. When an object is deleted, bound data are deleted too.


## How it works?

