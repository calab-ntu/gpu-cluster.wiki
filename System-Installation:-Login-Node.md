## Installation Procedure

1. Follow everything in [[System Installation: Computing Node|System Installation: Computing Node]] with following change.
   1. Install CentOS 7
      1. Installation summary: <br>
         - [x] Additional Development
         - [x] Compatibility Libraries
         - [x] Development Tools
         - [x] Emacs
         - [x] File and Storage Server
         - [x] Hardware Monitoring Utilities
         - [x] Infiniband Support
         - [x] Legacy X Window System Compatibility
         - [x] Network File System Client
         - [x] Platform Development
         - [x] Python
         - [x] Technical Writing
         - [x] Email Server
         - [x] Identity Management Server
         - [x] KDE
         - [x] Security Tools
         - [x] System Administration Tools

      2. Set up network <br>
         Edit `/etc/sysconfig/network-scripts/ifcfg-XXX`, where XXX is usually "enpXXX" <br>
         BOOTPROTO=static <br>
         ONBOOT=yes <br>
         IPADDR=192.168.0.100 <br>
         GATEWAY=192.168.0.1 <br>
         NETMASK=255.255.255.0 <br>
         DNS1=140.112.254.4

      3. NFS client
         * Mount all remote folders <br>
           Do not mount `/software`
           ```
           mount /software; mount /home; mount /work1; mount /project; mount /projectX; mount /projectY; mount /projectZ
           ```

<br>

## Links
* [[ Home Page | Home ]]
* [[ System Installation | System Installation ]]
