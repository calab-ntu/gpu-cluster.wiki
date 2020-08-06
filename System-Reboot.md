## Shutdown Procedure
1. Shutdown computing nodes
2. Shutdown login node
3. Shutdown Tumaz
4. Shutdown eater & ironman
5. [Optional] Log in to the switch, shut down the switch manually, and then unplug the two power cords. <br>
   Check https://github.com/calab-ntu/eureka/wiki/System-Installation%3A-InfiniBand about `Switch Shut Down`.
6. [Optional] Turn off the big cooling fans.

## Checklist Before Booting Up System
1. Power lines
   1. IB Switch power cables (2)
   2. Ethernet switch power cables (1)
   3. Power cables of each nodes (34)
   4. NAS (4)
   5. tumaz (1)
2. Cables of each nodes 
   1. CPU (8+8 pins)
   2. MB (24 pins)
   3. Water PUMP (USB mini-b & 4 pins fan power)
   4. GPU (8+6 or 8+8 pins)
   5. IB card and cable
   6. Ethernet cable

## Boot Procedure
1. [Optional] Plug the two power cords, log in to the switch, and then enable the subnet manager. <br>
   Check https://github.com/calab-ntu/eureka/wiki/System-Installation%3A-InfiniBand about `Switch Login`, and `Enable OpenSM` (Subnet Manager).
2. Boot eater & ironman
3. Boot Tumaz
4. Boot login node
5. Boot computing nodes
   1. Boot one node on a strip at a time to prevent surge current over the limit of the strip.
6. [Optional] Turn on the big cooling fans.


## Checklist After Booting Up System
1. `pbsnodes -l all` to confirm that all nodes are online
2. Check the temperature of each node
3. **For each node**, ensure there is no error about `[system] Failed to activate service 'org.freedesktop.login1': timed out` in `/var/log/messages`
4. **For each node**, check the IB bandwidth returned by `ibstatus |grep rate` is `100 Gb/sec (4X EDR)`.


<br>

## Links
* [[ Home Page | Home ]]
