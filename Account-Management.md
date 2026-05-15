## Add Users
* [Migrate existing users from spartan to tumaz](#Migrate-existing-users-from-spartan-to-tumaz)
* [Adding new users](#Adding-new-users)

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
   useradd NewID -m --uid UID --gid GID -c "FullName (Email) Organization"
   ```
   > Teacher name could be attached after organization if he/she is a student.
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
10. Add new account information to LDAP server database.
    1. Grep new user information from `/etc/passwd`: `grep [new account] /etc/passwd > new_acc`
    2. Convert passwd to ldap file: `/usr/share/migrationtools/migrate_passwd.pl ./new_acc > new_acc.ldif`
    3. Add new user to LDAP data base: `ldapadd -x -W -D "cn=admincalab,dc=tumaz,dc=gpucluster,dc=calab" -f new_acc.ldif`
    4. Refresh LDAP informaiton on NASes
        1. `eater`: `Control Panel` > `Domain / LDAP` > `LDAP users` > `Refresh LDAP data`
        2. `eater`: `Control Panel` > `Domain / LDAP` > `LDAP users` > `Refresh LDAP data`
        3. `pacific`: `Control Panel` > `Domain / LDAP` > `LDAP users` > `Refresh LDAP data`
11. Set quota (btrfs) on `ironman:/work1` for new user<br/>
    1. Login to `ironman` DSM<br/>
    2. `File Station` > `gpucluster1` > `Create` > `Folder`<br/>
    3. Name new folder as new user name<br/>
    4. `root@eureka`:`chmod 755 /work1/UserName`
    5. `root@eureka`:`chown UserName:group /work1/UserName`
12. Set quota (btrfs) on `ironman:/work1` for new user<br/>
    1. Login to `ironman` DSM<br/> <br/>
    2. `Control Panel` > `Domain / LDAP` > `LDAP users` > Choose new user > `Edit` > `Quota`
    3. `gpucluster1` > 500 G > `Apply`
13. Copy name and email of new account to the end of `/projectW/job_log/emails`
14. Generate google authenticator key for user
    1. `su [New User]`
    2. `google-authenticator` and press enter to apply default settings.
    3. Copy the key and paste to the email for user
15. Mail to the new user include following content:
    * Server IP and port
    * Account name and password
    * Authentication key

&dagger; UID is the number following "next"<br/>
Open tumaz:/etc/passwd, then you will see...
```bash
###############################################
#  computational astrophysics lab (next 1053) #
###############################################
```
&Dagger; GID is `1000` if this new coming user is in calab; otherwise, ask Prof. Schive.

### Change user UID
1. @tumaz          Modify /etc/passwd
2. @tumaz          Refresh NIS by `/usr/lib/yp/ypinit -m` > "ctrl-D" > "y"
3. @tumaz          Modify LDAP account node
   1. Create an modify.ldif with content:
      ```
      dn:          cn=tester,dc=tumaz,dc=gpucluster,dc=calab
      changeType:  modify
      replace:     uidNumber
      uidNumber:   [New UID]
      ```
   2. `ldapmodify -h 127.0.0.1 -W -D "cn=admincalab,dc=tumaz,dc=gpucluster,dc=calab" -f modify_user.ldif`
4. @ironman, eater & pacific Refresh LDAP data in DSM
5. @eureka & spock Change ownership of user files `find /home/[user name] -uid [old uid] -exec chown -h [new uid] {} +` ref. https://askubuntu.com/questions/16700/how-can-i-change-my-own-user-id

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
