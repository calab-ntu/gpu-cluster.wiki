## Node List

*Definitions of all abbreviations (e.g., WC, PS) are given under this table*

| Node | Type | GPU | CPU | MB | RAM | WC | HD | PSU | PS | Known Issues |
|:---|:---:|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| eureka00 | L | 2080-E        | 2950X | G6 | F16G *x8*:     |  |  |  | 04      | Failure count: 0 <br> *RAM frequency is 2667 instead of 2933 |
| eureka01 | C | 2080S-A       | 2950X | G6 | P16G *x8*: <br> 0E08B924 <br> 1008BB24 <br> 0C08C724 <br> 0D08C724 <br> 0D08E724 <br> 1308F424 <br> 0B08B724 <br> 0B08BA24      |  |  |  | 04      | Failure count: 0 |
| eureka02 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 04      | Failure count: 0 |
| eureka03 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 03      | Failure count: 0 |
| eureka04 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 01      | Failure count: 0 |
| eureka05 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 03      | Failure count: 1 <br> *Non-deterministic simulation results |
| eureka06 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 03      | Failure count: 0 |
| eureka07 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 01      | Failure count: 0 <br> *Large CPU temperature oscillation |
| eureka08 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 14      | Failure count: 0 |
| eureka09 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 14      | Failure count: 0 |
| eureka10 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 14      | Failure count: 0 <br> *Large CPU temperature oscillation |
| eureka11 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 12      | **Failure count: 4** |
| eureka12 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 02      | Failure count: 0 <br> *Freeze frequently before switching CPU with eureka33 |
| eureka13 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 12      | Failure count: 0 |
| eureka14 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 11      | Failure count: 1 |
| eureka15 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 11      | Failure count: 2 |
| eureka16 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 11      | Failure count: 2 |
| eureka17 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 09      | Failure count: 0 |
| eureka18 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 09      | Failure count: 0 |
| eureka19 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 01      | Failure count: 0 |
| eureka20 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 09      | Failure count: 0 |
| eureka21 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 08      | Failure count: 0 |
| eureka22 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 08      | Failure count: 0 |
| eureka23 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 08      | Failure count: 1 |
| eureka24 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 07      | Failure count: 1 <br> *IB port_rcv_errors overflow |
| eureka25 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 07      | Failure count: 2 |
| eureka26 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 07      | Failure count: 1 |
| eureka27 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 06      | Failure count: 0 |
| eureka28 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 06      | Failure count: 0 |
| eureka29 | C | 2080S-A       | 2950X | G6 |                |  |  |  | 06      | Failure count: 1 |
| eureka30 | C | 2080S-A       | 2950X | G6 |                |  |  |  | XX      | Failure count: 0 |
| eureka31 | C | 2080-E        | 2950X | G6 |                |  |  |  | XX      | Failure count: 0 |
| eureka32 | C | 2080-E        | 2950X | G6 |                |  |  |  | 02      | Failure count: 0 |
| eureka33 | C | TitanX-G *x2* | 2950X | G6 |                |  |  |  | 02      | Failure count: 0 <br> *One memory stick is missing <br> *One memory slot malfunctioned before switching CPU with eureka12 <br> *One GPU cannot be found by CUDA device query |
| tumaz    | N |               |       |    |                |  |  |  | XX      | Failure count: 0 |
| ironman  | S |               |       |    |                |  |  |  | 08 *x2* | Failure count: 0 |
| eater    | S |               |       |    |                |  |  |  | 12 *x2* | Failure count: 0 |


## Abbreviations

### Type
* **L**: Login node
* **C**: Computing node
* **N**: NIS server
* **S**: Storage server

### GPU
* **2080-E**: GeForce RTX 2080 (EVGA)
* **2080S-A**: GeForce RTX 2080 Super (ASUS)
* **2080S-E**: GeForce RTX 2080 Super (EVGA)
* **2080S-G**: GeForce RTX 2080 Super (GIGABYTE)
* [*TBV*] **TitanX-G**: GeForce TITAN X (GIGABYTE)

### CPU
* **2950X**: AMD Ryzen Threadripper 2950X 16-Core Processor

### MB
* **G6**: ASRock X399 Phantom Gaming 6

### RAM
* [*TBV*] **F16G**: HyperX Fury DDR4 2933 16GB
* [*TBV*] **P16G**: HyperX Predator DDR4 3000 16GB

### WC (Water Cooler)

### HD (Hard Disk)

### PSU (Power Supply Unit)

### PS (Power Strip)

<br>

## Links
* [[Home Page | Home ]]
