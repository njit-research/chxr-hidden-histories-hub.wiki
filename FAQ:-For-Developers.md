## What parts of our application require a VPN to access?
- Running the VR application in the headset
- Running the VR application in the Unity editor
- Running an instance of the website locally
- Accessing any of our Azure resources remotely or through the Azure portal

## I'm using the Cisco VPN and my access is still getting blocked. What can I do?
First, double-check that you are using the *correct* VPN address. The default VPN address is `vpn.njit.edu`. This may work for some other applications, but will not work when using our tool. Our tool requires a full tunnel VPN, which can be provided by NJIT's library VPN, which can be accessed via the address `libraryvpn.njit.edu`. To learn more about this, you may consult this [IST knowledge article](https://nexus.njit.edu/highlander_nexus?id=kb_article&sysparm_article=KB0011508).

If you are indeed on the libary VPN and still cannot access this tools, consider coming onto campus and connecting to NJIT network here.

## How much storage do we have on Azure?
We use a standard StorageV2 (general purpose v2) account on Azure to host our data. This kind of account has a maximum storage of [5 pebibytes](https://learn.microsoft.com/en-us/azure/storage/common/scalability-targets-standard-account#scale-targets-for-standard-storage-accounts-and-disk-access-resources) (aka about 5 petabytes). Suffice to say, this a lot of storage and should serve our use cases well.