## Per-node Logs

| Node | Logs | Issues |
|:---|:---|:---|
| eureka00 | **[2020/04/03] IB card is missing.** `lspci -v \| grep Mellanox` shows nothing. | * Failure count: 0 <br> * RAM frequency is 2667 instead of 2933 |
| eureka01 |  | * Failure count: 0 |
| eureka02 | [2020/04/03] Begin burn-in test. | * Failure count: 0 |
| eureka03 | [2020/04/04] Begin burn-in test. | * Failure count: 0 |
| eureka04 | [2020/04/03] Begin burn-in test. | * Failure count: 0 |
| eureka05 | [2020/04/06] Memory test passes (120Hr). <br> [2020/04/06] Marked online with the `testq` queue. Begin burn-in test. | * Failure count: 1 <br> * Non-deterministic simulation results |
| eureka06 | [2020/04/03] Begin burn-in test. | * Failure count: 0 |
| eureka07 | [2020/04/03] Begin burn-in test. <br> **[2020/04/05] Burn-in test failed.** Incorrect `Data_000003`, though differences in `Record__TimeStep` are of round-off errors. Reboot and initiate a 2nd test. | * Failure count: 0 <br> * Large CPU temperature oscillation <br> * Burn-in test failed |
| eureka08 |  | * Failure count: 0 |
| eureka09 |  | * Failure count: 0 |
| eureka10 |  | * Failure count: 0 <br> * Large CPU temperature oscillation |
| eureka11 | [2020/04/03] Begin burn-in test. | *** Failure count: 4** |
| eureka12 |  | * Failure count: 0 <br> * Freeze frequently before switching CPU with eureka33 |
| eureka13 |  | * Failure count: 0 |
| eureka14 |  | * Failure count: 1 |
| eureka15 | **[2020/04/07] Down unexpectedly. Marked offline** <br>[2020/04/08] The connection of PSU lines are good. Reboot with reinsert memories. | *** Failure count: 3** |
| eureka16 | **[2020/04/01] Down unexpectedly.** <br>[2020/04/06] The connection of PSU lines are good. Reboot with reinsert memories. | * Failure count: 2 |
| eureka17 |  | * Failure count: 0 |
| eureka18 |  | * Failure count: 0 |
| eureka19 |  | * Failure count: 0 |
| eureka20 |  | * Failure count: 0 |
| eureka21 |  | * Failure count: 0 |
| eureka22 |  | * Failure count: 0 |
| eureka23 |  | * Failure count: 1 |
| eureka24 | **[2020/03/??] IB port_rcv_errors overflow.** `ibdiagnet` shows `port_rcv_errors : 65535 (overflow)`. <br> [2020/04/03] Begin burn-in test. <br> **[2020/04/04] Burn-in test failed**. Incorrect `Data_000001`, though differences in `Record__TimeStep` are of round-off errors. 2nd test also failed. Reboot and start a 3rd test. | * Failure count: 1 <br> * Burn-in test failed |
| eureka25 | **[2020/04/02] Down unexpectedly.** <br>[2020/04/06] The connection of PSU lines are good. Reboot with reinsert memories. <br> **[2020/04/07] Down unexpectedly. Marked offline** | *** Failure count: 3** |
| eureka26 |  | * Failure count: 1 |
| eureka27 |  | * Failure count: 0 |
| eureka28 |  | * Failure count: 0 |
| eureka29 |  | * Failure count: 1 |
| eureka30 |  | * Failure count: 0 |
| eureka31 | [2020/04/04] Begin burn-in test. | * Failure count: 0 |
| eureka32 | [2020/04/04] Begin burn-in test. | * Failure count: 0 |
| eureka33 | **[2020/03/26] One Titan X GPU is missing.** `/software/cuda/10.2/NVIDIA_CUDA-10.2_Samples/1_Utilities/deviceQuery/deviceQuery` shows `Detected 1 CUDA Capable device(s)` but `nvidia-smi -q` reports `Attached GPUs : 2`. <br> [2020/03/27] Marked offline. <br> [2020/04/06] The missing Titan X GPU is back by setting `export CUDA_VISIBLE_DEVICES=0,1` in `/etc/rc.local` and reboot. <br> [2020/04/06] Marked online with the `testq` queue. Begin Burn-in test. <br> **[2020/04/06] Down unexpectedly and immediately after initiating the burn-in test.** Switch the power input to an isolated 15A plug and reboot. Begin burn-in test again. <br> **[2020/04/06] 2nd Burn-in test failed with the error `NPar_Lv_Sum (646758) != expect (646750) !!`.** Begin a 3rd burn-in test. | * Failure count: 1 <br> * One memory stick is missing <br> * One memory slot malfunctioned before switching CPU with eureka12 |
| tumaz    |  | * Failure count: 0 |
| ironman  |  | * Failure count: 0 |
| eater    |  | * Failure count: 0 |

## System-wide Logs
| Time | Logs |
|:---|:---|
| 2020/04/05, 13:04 | Switch to `testq` on nodes 02, 03, 04, 06, 07, 11, 24, 31, 32 for the burn-in test. |
| 2020/04/06, 12:27 | Install dulwich (with `pip install dulwich`). |

## System Testing Results
### [[ Burn-in Test | System-Log:-Burn-In-Test ]]
### [[ RAM Test | System-Log:-RAM-Test ]]


<br>

## Links
* [[ Home Page | Home ]]
