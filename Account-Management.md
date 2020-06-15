## Add Users
###  Migrate exiting user on spartan to tumaz

1. 
   ```bash
   sudo -i
   ```
2. Copy the whole line that contains the target user from `/etc/passwd` on spartan and append it to the same file on tumaz <br>
   > don't modify UID and GID!

3. Copy the whole line that contains the target user from `/etc/shadow` on spartan and append it to the same file on tumaz <br>
   > don't modify any characters!

4. Keep our database up-to-date and release it to NIS clients
   ```bash
   /usr/lib/yp/ypinit -m
   #hit [ctrl]-d 
   #hit [y]
   ```
5. Make home directory for migrating user
   ```bash
   mkhomedir_helper <user ID>
   ```
> When make home directory (`mkhomedir_helper`) for migrating user on ubuntu, this function will automatically set up in `.bashrc`.
> ```
> # If not running interactively, don't do anything
> case $- in
>     *i*) ;;
>      *) return;;
> esac
> ```
> Directory `/etc/skel/` is used to initiate home directory when a user is first created. So you could modify the `/etc/skel/.bashrc` directly. By doing so, all new user will not encounter the same issue.

### Add new coming user
0. `ssh tumaz`<br/>
1. `sudo -i`<br/>
2. Add new coming user with specified UID&dagger;/GID&Dagger;
   ```bash
   adduser NewID --uid <UID> --gid <GID>
> ```
> click [Enter] successively
> Is the information correct? [Y/n] Y
> ```
3. Open `tumaz:/etc/passwd`
4. Cut the line `NewID:x:1003:1004:,,,:/home/tester2:/bin/bash` (appear on the last line) and paste to the proper position. e.g., `Master`
5. Add formal English name and email for new user<br/>
   before adding:
   ```bash
   NewID:x:1003:1004:,,,:/home/tester2:/bin/bash
   ```
   after adding:
   ```bash
   NewID:x:1003:1004:My name (mymail@gamil.com):/home/tester2:/bin/bash
   ```
6. Add `1` to the number following `next`&dagger; (In this case 1053->1054)
   ```bash
   vi /etc/passwd
   ```
7. Keep our database up-to-date and release it to NIS clients
    ```bash
    /usr/lib/yp/ypinit -m
    #hit [ctrl]-d 
    #hit [y]
    ```
8. Check the owership for all user on `eureka00:/home` and `tumaz:/home`

9. Initiate eureka environment
    ```bash
    su NewID@eureka
    sh /work1/shared/eureka/helper_script/ssh_first_time.sh
    ```
10. Set quota (ext4) on `tumaz:/home/NewID` for new user (All numbers in below commands are fixed. Do not modified)<br/>
    a. `ssh OurLabID@tumaz`<br/>
    b. `sudo -i`<br/>
    c. `setquota -u tseng 200M 220M 0 0 /`<br/>
    d. `setquota -t 864000 864000 /`<br/>
    e. `quota -vs NewID`<br/>
11. Migrating user from `tumaz` to `iromman`<br/>
    a. copy the line `NewID:x:1003:1004:,,,:/home/tester2:/bin/bash` from `tumaz:/etc/passwd` to `iromman:/etc/passwd`<br/>
    b. add `NewID:*:16770:0:99999:7:::` to the last line in `ironman:/etc/shadow`<br/>
12. Set quota (btrfs) on `ironman:/work1` for new user<br/>
    a. `ssh OurLabID@@ironman`<br/>
    b. `sudo -i`<br/>
    c. `mkdir /volume1/gpucluster1/NewID`<br/>
    d. `chown NewID:calab /volume1/gpucluster1/NewID/`<br/>
    e. `btrfs subvolume create /volume1/gpucluster1/NewID`<br/>
    f. `btrfs qgroup limit 500MB /volume1/gpucluster1/NewID`<br/>
    g. `btrfs qgroup show .`<br/>

&dagger; UID is the number following "next"<br/>
Open tumaz:/etc/passwd, then you will see...
```bash
###############################################
#  computational astrophysics lab (next 1053) #
###############################################
```
&Dagger; GID is `1000` if this new comming user is in calab; otherwise, ask Prof. Schive.

## Disk Quota
### Ext4 (`tumaz:/home`, `eater:/projectY`, and `ironman:/work1`)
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
   ![](https://github.com/calab-ntu/eureka/blob/master/images/eater_create_account_step_01.png?raw=true?raw=true)<br/>
   ![](https://github.com/calab-ntu/eureka/blob/master/images/eater_create_account_step_02.png?raw=true?raw=true)<br/>
   6. `ssh OurLabID@eater`
   7. `sudo -i`
   8. `chown NewID:calab /volume1/gpucluster3/NewID`
*  create a directory for user on `eater:/projectY`
   > Ref: https://blog.xuite.net/m740138.m740138/blog/35596395-QUOTA
   1. `ssh OurLabID@eater`
   2. `sudo -i`
   3. `mkdir /volume1/gpucluster3/NewID`
   4. `chown NewID:calab /volume1/gpucluster3/NewID`

*  Set quota for user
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

###  btrfs (`ironman:/projectX` and `eater:/projectZ`)
*  Create a directory for user on `eater:/projectZ`
   > Ref: https://blog.xuite.net/m740138.m740138/blog/35596395-QUOTA
   1. `ssh OurLabID@eater`
   2. `sudo -i`
   3. `mkdir /volume2/gpucluster4/NewID`
   4. `chown NewID:calab /volume2/gpucluster4/NewID`

*  Set quota
   1. `btrfs subvolume create /volume2/gpucluster4/NewID`
   2. `btrfs qgroup limit 5T /volume2/gpucluster4/NewID`

*  Show quota
   ```bash
   btrfs qgroup show -pcreF /volume2/gpucluster4/NewID/
   btrfs qgroup show .
   ```

## SSH access
1. Edit `/etc/ssh/sshd_config`
   ```
      # Disable ssh access for all non-root users
      AllowUsers root

      # Allow ssh access to a particular user or group
      AllowUsers user_name

      # Deny ssh access to a particular user or group
      DenyUsers user_name
   ```
2. Restart the ssh daemon
   ```bash
   systemctl restart sshd
   ```

<br>

## Links
* [[ Home Page | Home ]]
