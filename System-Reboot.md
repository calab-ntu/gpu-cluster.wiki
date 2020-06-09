## Shutdown Procedure
1. Shutdown computing nodes
2. Shutdown login node
3. Shutdown Tumaz
4. Shutdown eater & ironman
5. **Optional** Log in to the switch, shut down the switch manually, and then unplug the two power cords. <br>
   Check https://github.com/calab-ntu/eureka/wiki/System-Installation%3A-InfiniBand about `Switch Shut Down`

## Check List Before Bootup System
1. Power lines
   1. IB Switch power cables (2)
   2. Ethernet switch power cables (1)
   3. Power cables of each nodes (34)
2. Cables of each nodes 
   1. CPU
   2. MB
   3. Water PUMP
   4. GPU
3. After boot up system
   1. check temperature of each nodes

## Boot Procedure
0. **Optional** Plug the two power cords, log in to the switch, and then enable the subnet manager. <br>
   Check https://github.com/calab-ntu/eureka/wiki/System-Installation%3A-InfiniBand about `Switch Login`, and `Enable OpenSM` (Subnet Manager)
1. Boot eater & ironman
2. Boot Tumaz
3. Boot login node
4. Boot computing nodes
   1. Boot one node on a strip at a time to prevent surge current over the limit of the strip.

<br>

## Links
* [[ Home Page | Home ]]
