## Add Users
*  migrate exiting user on spartan to tumaz
   1. 
   ```bash
   sudo -i
   ```
   2. copy the whole line that contains the target user from passwd file on spartan and append it to the same file on tumaz <br>
      > don't modify UID and GID!
      1. `vi /etc/passwd`
      2. `vi /etc/group`

   3. copy the whole line that contains the target user from shadow file on spartan and append it to the same file on tumaz <br>
      > don't modify any charactors!
      ```bash
      vi /etc/shadow
      ```
   4. keep our database up-to-date and release it to NIS clients
      ```bash
      /usr/lib/yp/ypinit -m
      #hit [ctrl]-d 
      #hit [y]
      ```
   5. make home directory for user
      ```bash
      mkhomedir_helper <user ID>
      ```

## Disk Quota
WIP

<br>

## Links
* [[ Home Page | Home ]]
