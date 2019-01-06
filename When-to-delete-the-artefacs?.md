## Copy utility

The utility saves all validation data into a hive. The hive is located into the folder ```.smk-hive``` at the root of the source or destination repository if you use 'local'. Instead, informations are stored as metadata of each objects stored in the cloud bucket solution.

When you use a ```/src=local``` or ```/dst=local```, when a file is deleted, the validation data are not automatically deleted for a performance reason.