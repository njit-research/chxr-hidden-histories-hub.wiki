FAQ mostly aimed at developers 

## How much storage do we have on Azure?
We use a standard StorageV2 (general purpose v2) account on Azure to host our data. This kind of account has a maximum storage of [5 pebibytes](https://learn.microsoft.com/en-us/azure/storage/common/scalability-targets-standard-account#scale-targets-for-standard-storage-accounts-and-disk-access-resources) (aka about 5 petabytes). Suffice to say, this a lot of storage and should serve our use cases well.