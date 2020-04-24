## Installation Procedure
### server
1. 
   ```bash
   apt-get install nfs-kernel-server nfs-common # for tumaz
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
### client
1. restart
   ```bash
   /etc/init.d/nfs-kernel-server restart
   ```
2. check
   ```bash
   showmount -e <NFS IP>
   ```
3. mount
   ```bash
   mount -t nfs 192.168.0.253:/volume1/gpucluster3 /projectY/
   ```
   or edit `/etc/fstab`
   ```
   "tumaz:/home   /home    nfs    defaults     0 0"
   ```
4. mount
   ```bash
   mount -a
   ```
## Degraded
1. Directly draw out the broken disk (hot-swapping)

2. Insert the new disk into NFS

3. open Quick link for ironman or eater

   * eater:   http://140.112.104.92:49481/
   * ironman: https://140.112.104.92:61662/

4. Storage Manager <br>
   1. choose the degraded Disk Group <br>
   2. click `Manage` <br>
   3. follow the wizard instructions

## Quota
### Ext4
1. set quota on NAS
   > Ref: https://blog.xuite.net/m740138.m740138/blog/35596395-QUOTA
   1. `ssh eureka`
   2. `su`
   3. `mkdir [user name]`
   4. `chown [user name]:calab [user name]/`
   5. `ssh admincalab@eater`
   6. `sudo -i`


2. turn off quota
   ```bash
   quotaoff -a
   ```
3. turn on quota
   ```bash
   quotaon -auvg
   ```
4. set quota for user
   ```
   # A: name
   # B: quotaformat
   # C: block-softlimit (kB)
   # D: block-hardlimit (kB)
   # E: inode-softlimit
   # F: inode-hardlimit
   # G: moumt point ()
 
   #               A  B                C          D E F        G
   setquota -u tseng -F vfsv0 5368709120 5368709120 0 0 /volume1

   # MB =       1024 kB
   # GB =    1048576 kB
   # TB = 1073741824 kB
   ```
5. report quoata
   ```bash
   repquota -auvs
   ```

###  btrfs
1. set quota
   1. `btrfs subvolume create /volume2/gpucluster4/[userName]`
   2. `btrfs qgroup limit 5T /volume2/gpucluster4/[userName]`

2. show quota
   ```bash
   btrfs qgroup show -pcreF /volume2/gpucluster4/[userName]/
   btrfs qgroup show .
   ```
## MIS
1. create a space on eater for existing user on `eureka`
   1. register target user info in `/etc/passwd` and `/etc/shadow` on `tumaz`
   2. `ssh gamer04`
   3. `ssh admincalab@eater`
   4. `sudo -i`
   5. `cd /volume1/gpucluster3`
   6. `mkdir <user_name>`
   7. `chown uid:gid user_name`
   > where uid and gid are recoded in /etc/passwd on spartan

2. expand storage volume
   1. `open DSM`
   2. `storage manager`
   3. `storage pool`
   4. `Action`
   5. `add drive`

3. add new storage volume
   1. `storage manager`
   2. `volume`
   3. `create`
   4. `@server: chown 1035:1000 gpucluster4/`
   5. `@server: chmod 755 gpucluster4/`
   6. `@server: vi /etc/exports`

      wait for a min...

   7. `@server: exportfs -arv`

4. change_from_ext4_volume_to_btrfs_volume <br>
   https://www.synology.com/en-us/knowledgebase/DSM/tutorial/Storage/How_to_change_from_ext4_volume_to_btrfs_volume

## Repair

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
