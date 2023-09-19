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
    * `Security`:
    * `Firewall`:
3. NFS server <br>
    WIP
4. SSH enable <br>
    WIP

## 3. Storage pool and shared directories
WIP