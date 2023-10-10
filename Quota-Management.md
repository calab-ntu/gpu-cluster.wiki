## Ext4 (`tumaz:/home`)
First, `ssh` to `tumaz` or `eater`:
*  Turn off quota
   ```bash
   quotaoff -a
   ```
*  Turn on quota
   ```bash
   quotaon -auvg
   ```
*  Create an account on eater
   1. Go to GUI interface by internet browser
   2. Control panel
   3. User
   4. Create user
   5. Except for these two steps, the others follow the preset values. (PWD is set to the same as root on eureka)
   [[images/eater_create_account_step_01.png | alt=eater_create_account_step_01]]<br/>
   [[images/eater_create_account_step_01.png | alt=eater_create_account_step_02]]<br/>
   6. `ssh OurLabID@eater`
   7. `sudo -i`
   8. `chown NewID:calab /volume1/gpucluster3/NewID`
*  create a directory for user on `eater:/projectY`
   > Ref: https://blog.xuite.net/m740138.m740138/blog/35596395-QUOTA
   1. `ssh OurLabID@eater`
   2. `sudo -i`
   3. `mkdir /volume1/gpucluster3/NewID`
   4. `chown NewID:calab /volume1/gpucluster3/NewID`

*  Set quota for user (4TB is limit)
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
   > The maximum volume of Ext4 format is limited as 4T.
*  Report quoata
   ```bash
   repquota -auvs
   ```

##  btrfs (`ironman:/work1`, `ironman:/projectX`, `eater:/projectY`, `eater:/projectZ`, `eater:/projectW`, `pacific:/projectV`)
*  Create a directory for user on `eater:/projectZ`
   > Ref: https://blog.xuite.net/m740138.m740138/blog/35596395-QUOTA
   1. `ssh OurLabID@eater`
   2. `sudo -i`
   3. `btrfs subvolume create /volume2/gpucluster4/NewID`
   4. `chown NewID:calab /volume2/gpucluster4/NewID`

*  Delete a directory
   `btrfs subvolume delete [Directory Path]`

*  Set quota
   1. Make sure the total quota left is enough.(Check https://github.com/calab-ntu/eureka/wiki/Storage)
   2. `sudo btrfs qgroup limit [quota] /volume2/gpucluster4/NewID`
   3. `sudo btrfs usrquota limit -u [userID_number] [quota] /volume2/gpucluster4/NewID`
   4. Update the page https://github.com/calab-ntu/eureka/wiki/Storage

*  Show quota
   ```bash
   sudo btrfs qgroup show -pcreF /volume2/gpucluster4/NewID/
   sudo btrfs usrquota show /volume2/gpucluster4/NewID
   ```