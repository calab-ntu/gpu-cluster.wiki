## Eureka
1. One Login node + 33 Computing nodes
2. Each computing node has
   * One AMD 16-cores CPU (Ryzen Threadripper 2950X) with 128 GB memory
   * One NVIDIA GPU (GeForce RTX 2080 Super) with 8 GB memory
   * See [[ System Specification | System Specification ]] for details
3. [[Storage | Storage]]: ~350 TB
4. Interconnect: InfiniBand 100 Gb/s EDR

## Best Practice
1. Avoid conducting expensive simulations/analysis on the login node.
2. Avoid storing simulation data under `/home` (which has a 1 GB quota) &#8594; use `/work1`.


## Links

[[ Home | Home ]]