## Add Users
###  Migrate existing users from spartan to tumaz

1. 
   ```bash
   sudo -i
   ```
2. Copy the whole line that contains the target user from `spartan:/etc/passwd` and append it to `tumaz:/etc/passwd` <br>
   > don't modify UID and GID!

3. Copy the whole line that contains the target user from `spartan:/etc/shadow` and append it to `tumaz:/etc/shadow` <br>
   > don't modify any characters!

4. Keep NIS database up-to-date and release it to NIS clients
   ```bash
   /usr/lib/yp/ypinit -m
   #hit [ctrl]-d 
   #hit [y]
   ```
5. Make home directory for migrating user
   ```bash
   mkhomedir_helper <user ID>
   ```
6. Copy name and email of new account to the end of `/projectW/job_log/emails`

> When make home directory (`mkhomedir_helper`) for migrating user on ubuntu, this function will automatically set up in `.bashrc`.
> ```
> # If not running interactively, don't do anything
> case $- in
>     *i*) ;;
>      *) return;;
> esac
> ```
> Directory `/etc/skel/` is used to initiate the home directory when a user is first created. So you could modify the `/etc/skel/.bashrc` directly. By doing so, all new users will not encounter the same issue.

### Adding new users
0. `ssh tumaz`<br/>
1. `sudo -i`<br/>
2. Add new coming user with the specified UID&dagger;/GID&Dagger;
   ```bash
   useradd NewID -m --uid UID --gid GID -c "FullName (Email)"
   ```
3. Set password (under `sudo -i`)
   ```bash
   passwd NewID
   ```
3. Open `tumaz:/etc/passwd` and edit environment from `sh` to `bash` 
4. Cut the line `NewID:x:1003:1004:,,,:/home/tester2:/bin/bash` (appear on the last line) and paste it to the proper position. e.g., `Master`

5. Add `1` to the number following `next`&dagger; (In this case 1053->1054)
   ```bash
   vim /etc/passwd
   ```
6. Keep NIS database up-to-date and release it to NIS clients
    ```bash
    /usr/lib/yp/ypinit -m
    #hit [ctrl]-d 
    #hit [y]
    ```
7. Check the ownership for all user on `eureka00:/home` and `tumaz:/home`
    ```bash
    eureka $ ls -l /home/NewID
    tumaz  $ ls -l /home/NewID
    ```
8. Initiate eureka environment
    ```bash
    su NewID@eureka
    sh /work1/shared/eureka/helper_script/ssh_first_time.sh
    ```
9. Set quota (ext4) on `tumaz:/home/NewID` for new user (do NOT modify the numbers below) <br/>
    a. `ssh OurLabID@tumaz`<br/>
    b. `sudo -i`<br/>
    c. `setquota -u NewID 1024M 1024M 0 0 /`<br/>
    d. `quota -vs NewID` (check)<br/>
10. Migrating user from `tumaz` to `iromman`<br/>
    a. copy the line `NewID:x:1003:1004:,,,:/home/tester2:/bin/bash` from `tumaz:/etc/passwd` to `iromman:/etc/passwd`<br/>
    b. add `NewID:*:16770:0:99999:7:::` to the last line in `ironman:/etc/shadow`<br/>
11. Make directory for `NewID` on `eureka:/work1`<br/>
    a. `ssh OurLabID@ironman`<br/>
    b. `sudo -i`<br/>
    c. `btrfs subvolume create /volume1/gpucluster1/NewID`<br/>
    d. `chown NewID:calab /volume1/gpucluster1/NewID`<br/>
    e. `chmod 755 /volume1/gpucluster1/NewID`
12. Set quota (btrfs) on `ironman:/work1` for new user<br/>
    a. `ssh OurLabID@ironman`<br/>
    b. `sudo -i`<br/>
    c. `btrfs qgroup limit 500G /volume1/gpucluster1/NewID`<br/>
    d. `btrfs qgroup show -pcreF /volume1/gpucluster1/NewID/` (check)<br/>

13. Copy name and email of new account to the end of `/projectY/job_log/emails`

&dagger; UID is the number following "next"<br/>
Open tumaz:/etc/passwd, then you will see...
```bash
###############################################
#  computational astrophysics lab (next 1053) #
###############################################
```
&Dagger; GID is `1000` if this new coming user is in calab; otherwise, ask Prof. Schive.

### Change user group
0. Switch to super user.
   ```bash
   su
   ```
1. Change user group
   ```bash
   usermod -g [gid] [user name]
   ```
2. Change group of folders and files belongs to the user
   ```bash
   chown -R [user name]:[group name] [target folder]
   ```

## Delete Users
1. `ssh OurLabID@tumaz`
2. `sudo -i`
3. Delete user <br>
   1. `userdel [username]`
   2. ```
      /usr//lib/yp/ypinit -m
      #hit [ctrl]-d 
      #hit [y]
      ```
   3. Edit `/etc/passwd`
5. Delete user files and directories
   1. @tumaz <br>
      `rm -r /home/[username]`
   2. @ironman and eater
      1. `ssh [OurLabID]@ironman/eater`
      2. `sudo -i`
      3. `btrfs subvolume delete [target directory]`

## Disk Quota
### Ext4 (`tumaz:/home`)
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

###  btrfs (`ironman:/work1`, `ironman:/projectX` and `eater:/projectY`, `eater:/projectZ`)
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
   2. `sudo btrfs qgroup limit 5T /volume2/gpucluster4/NewID`
   3. Update the page https://github.com/calab-ntu/eureka/wiki/Storage

*  Show quota
   ```bash
   sudo btrfs qgroup show -pcreF /volume2/gpucluster4/NewID/
   sudo btrfs qgroup show .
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

## Find support
* Online costumer service: https://www.synology.com/zh-tw/company/contact_us
* Click `LiveChat`

## Back up or Move data to Other place.
1. Copy files from source path to target.
   ```rsync -avh [source] [target] > rsync.rep 2> rsync.error &```

2. Check if there is lost file or directory by using tool wrote in `/work1/xuanshan/file_consistancy_check/file_check.sh`
   Replace the target and source path in the file and execute.


<br>

## Links
* [[ Home Page | Home ]]
