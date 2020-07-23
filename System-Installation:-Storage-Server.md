## Installation Procedure
### Server
1. 
   ```bash
   apt-get install nfs-kernel-server nfs-common
   ```
2. 
   ```bash
   vi /etc/exports
   ```
3. 
   ```bash
   rpcbind start
   
   #GUI: enable NFS
   ```
### Client
1. Restart
   ```bash
   /etc/init.d/nfs-kernel-server restart
   ```
2. Check
   ```bash
   showmount -e <NFS IP>
   ```
3. Mount
   ```bash
   mount -t nfs 192.168.0.253:/volume1/gpucluster3 /projectY/
   ```
   or edit `/etc/fstab`
   ```
   "tumaz:/home   /home    nfs    defaults     0 0"
   ```
4. Mount all devices
   ```bash
   mount -a
   ```
## Degraded device encountered
1. Directly draw out the broken disk (hot-swapping)

2. Insert the new disk into NFS

3. Open Quick link for ironman or eater <br>
   > See `/porject/tseng/notes/eureka/NFS_INFO`

4. Storage Manager <br>
   1. choose the degraded Disk Group <br>
   2. click `Manage` <br>
   3. follow the wizard instructions

## Miscellaneous
1. Create a space on eater for existing user on `eureka`
   1. Register target user info in `/etc/passwd` and `/etc/shadow` on `tumaz`
   2. `ssh gamer04`
   3. `ssh admincalab@eater`
   4. `sudo -i`
   5. `cd /volume1/gpucluster3`
   6. `mkdir <user_name>`
   7. `chown uid:gid user_name`
   > where uid and gid are recoded in /etc/passwd on spartan

2. Expand storage volume
   1. `open DSM`
   2. `storage manager`
   3. `storage pool`
   4. `Action`
   5. `add drive`
   6. Drag HDDs on left side to right.
   7. Click `next`
   8. Click `apply`

3. Add new storage volume
   1. `storage manager`
   2. `volume`
   3. `create`
   4. Choose `Btrfs`
   5. 
   4. `@server: chown 1035:1000 gpucluster4/`
   5. `@server: chmod 755 gpucluster4/`
   6. `@server: vi /etc/exports`

      wait for a min...

   7. `@server: exportfs -arv`

4. change_from_ext4_volume_to_btrfs_volume <br>
   https://www.synology.com/en-us/knowledgebase/DSM/tutorial/Storage/How_to_change_from_ext4_volume_to_btrfs_volume

5. Synchronize with an NTP server
   1. `Control Panel` &#8594; `System` &#8594; `Regional Options` &#8594; `Time`
   2. Choose `Synchronize with an NTP server` and pick `pool.ntp.org` &#8594; `Update Now` &#8594; `Apply`

## Maintenance

If both signal light `power` and `alert` constantly flash ...

1. Turn NFS off

2. Pull all the hard disks halfway open,
   and then turn NFS on again to see if the power signal constantly flash <br>
    -> Do not pull out when the computer is on, Otherwise, the data will be lost <br>
    -> If you can't shut down after pressing for 10 seconds, unplug the power directly

2. If `power` and `alert` keeps flashing, which means that the motherboard has a problem.


3. If the warranty is expired, send it to 虹谷資訊 for Maintenance <br>
   https://www.hongku.com.tw/ <br>
   台北市大同區重慶北路一段1號5樓
   
   If warranty is not expired yet, send it to the store we originally bought it. <br>
   --> Label the indices for every diks before drawing out, like below. (very important!!!)

            -----------------------------------
            |           [power light]         |
            -----------------------------------
            |      1        |        2        |
            -----------------------------------
            |      3        |        4        |
            -----------------------------------
            |      5        |        6        |
            -----------------------------------
            |      7        |        8        |
            -----------------------------------
            |      9        |       10        |
            -----------------------------------
            |     11        |       12        |
            -----------------------------------


After the repair is completed:
1. Insert the hard drive back in the **original** order (very important!!!)
2. Boot
3. Finish (eureka will mount automatically)

<br>

## Links
* [[ Home Page | Home ]]
* [[ System Installation | System Installation ]]
