0. Reference
   1. https://blog.xuite.net/tolarku/blog/205091715-Unix+%E7%9A%84+NIS%2F+YP+Client+%E8%A8%AD%E5%AE%9A
   2. https://yungyuc.github.io/oldtech/debian/NISConf.html#id5
   3. https://docs.oracle.com/cd/E19683-01/816-7511/6mdgu0h22/index.html (recommended! If you encountered any troubles)

1. Network setting
   1. check and record the name of network interface (eg. `enp6s0`)
      ```bash
      ip link
      ```
   2. modify configure file for network
       ```bash
       vi /etc/netplan/50-cloud-init.yaml
       ```
      Enter the following information
      ```
        network:
           ethernets:
              enp6s0: # <-- this is the name of network interface you just found
                      addresses: [192.168.0.149/24]
                      gateway4: 192.168.0.1
                      nameservers:
                         addresses: [140.112.254.4]
                      dhcp4: no
      ```
   3. apply the previous modification
      ```bash
      netplan apply
      ```
   4. check network and DNS
      ```bash
      ping www.google.com
      ```
2. NIS master
   1. `apt-get update`
   2. `apt-get install nis`
   3. **optional** `apt-get install yp-tools`
   4. **optional** `apt-get install nfs-kernel-server`

   5. `vi /etc/default/nis`
      ```
      "NISSERVER=master"
      "SSERVER=master"
      "NISCLIENT=false"
      ```
   6. `vi /etc/ypserv.securenets`
      1. comment out this line at end:
         ```
         "0.0.0.0                0.0.0.0"
         ```
      2. append this line to the end. 
         > For security reason, this step is very important!
         ```
         "255.255.255.0   192.168.0.0"
         ```
   7. `vi /var/yp/Makefile`
      ```
      "MERGE_PASSWD=true"
      "MERGE_GROUP=true"
      ```

   8. modify the host file
      ```bash
      vi /etc/hosts 
      ```
   9. add users in sudo file
      ```
      vi /etc/sudoers
      ```

   10. give a new group name to NIS (eg. calab)
       ```bash
       vi /etc/group
       ```
       replace tumaz with new group name (eg. calab) <br>
       `"tumaz:x:1000: "` --> `"calab:x:1000: "`

   11. `service portmap restart`
   12. `service nis restart`
   13. `ypserv status`

3. trouble shooting
   1. check NIS domain name
      ```
      $ nisdomainname
      ```
   2. modify the NIS domain name
      ```bash
      vi /etc/defaultdomain
      ```
   3. apply the modifeid NIS domain name
      ```bash
      /usr/lib/yp/ypinit -m

      ps -e | grep rpcbind

      rpcinfo -p ypserver

      ps -e | grep yp

      rpcinfo gamer04
      ```
<br>

## Links
* [[ Home Page | Home ]]
* [[ System Installation | System Installation ]]
