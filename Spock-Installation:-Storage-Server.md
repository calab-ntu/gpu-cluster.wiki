## 1. Install System
1. Install disks and RAMs to NAS
2. Connect NAS with to a router and find the NAS on the browser with [web assistant](https://finds.synology.com/).
3. Follow the DSM install wizard to install DSM system.
    WIP

## 2. Network settings
1. Static ip <br>
    1. `Control Panel` > `Network` > `Network Interface` > `Create` > `Create Bond` <br>
    2. Choose Interfaces
    3. Configuration: <br>
        `Link Aggregation Mode`: `Adaptive Load Balancing` <br>
        `IPv4`: `Use Manual Configuration` <br>
        ```
        IP Address: [Available IP in LAN]
        Subnet Mask: 255.255.0.0
        Gateway: 192.168.0.1
        DNS Server: 192.168.0.1
        ```

2. Firewall settings <br>
    `Control Panel` > `Security`
    * `Firewall`
        - [x] Enable firewall
        - [x] Enable firewall notifications 
        <br>
        Edit firewall profile: <br>
        1. Allow LAN IP to access. <br>
        2. Allow IP in campus to access. <br>
        3. Deny all other IPs. <br>
    * `Protection` <br>
      * Auto Block <br>
        - [x] Enable auto block <br>

      * Denial-of-Service (DoS) Protection <br>
        Choose the `Network Interface`
        - [x] Enable DoS protection
3. NFS server <br>
    1. Enable NFS: `Control Panel` > `File Services` > `NFS` > `Enable NFS service`
    2. Choose `Maximun NFS Protocol`: `NFS4.1`
    3. `Addvanced Settings`: <br>
        - [x] Apply default UNIX permissions <br>
        `NFSv4/4.1 domain`: gpucluster.calab
4. SSH enable : `Control Panel` > `Terminal & SNMP` > `Terminal` <br>
    - [x] Enable SSH service <br>
    `Prot`: 22 <br>

## 3. Storage pool and shared folder
1. Create New storage pool and volume
    1. `Storage Manager` > `Storage` > `Create` > `Create Storage Pool` > Choose `RAID6`, name the Pool > `Next` > Choose Disks > `Next` > `Done`
    2. `Storage Manager` > `Storage` > `Create` > `Create Volume` > `Select Storage Pool` > `Modify allocated size`: `Max` > `Next` > `Select file system` : `btrfs` > `Next` > Skip the encryption settings: `Next` > `Apply`
2. Create new shared folder
    1. `Control Panel` > `Shared Folder` > `Create` > `Create Shared Folder`
    2. Edit properties:
        1. General
            * `Name`: gpucluster*
            * `Location`: choose the volume you want.
            - [ ] Restrict access to adminstrators only
        2. `Enable additional security measure`: `Skip` > `Next`
        2. Advanced
            - [x] Enable data checksum for advanced data integrity
    3. Enable NFS Permissins on Shared Folder:
        1. Choose shared folder > `edit` > `NFS Permissions` > `Create`
        2. Edit NFS rule: <br>
            `Hostname or IP`: 192.168.0.0/24 <br>
            `Privilege`: Read/Write <br>
            `Sqash`: No mapping <br>
            `Security`: sys <br>
            - [x] Enable asynchronous
