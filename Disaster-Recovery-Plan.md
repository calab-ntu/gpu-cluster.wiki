## Login Node Failed
* Reboot unexpectedly
  1. Replace RAMs on login node.
* System disk failure
  1. Change the disk with backup disk

## Computing Node Failed
* Node no response.
  * Reboot the failed node.

## Storage Server Failed
* Disk failure
  > Ref. https://kb.synology.com/zh-tw/DSM/help/DSM/StorageManager/storage_pool_repair?version=7
  1. Plug out the broken disk and replace with spare.
  2. Login to DSM and repair the RAID.
     1. `Storage Manager` > `Storage Management` > `Storage Pool`
     2. Choose the storage pool which degraded and select `Repair`.
* Directory not accessable
  * Reboot the NAS.

## NIS Server Failed
WIP
