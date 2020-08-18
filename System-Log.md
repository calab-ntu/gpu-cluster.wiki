* [Per-node Logs](#per-node-logs)
* [System-wide Logs](#system-wide-logs)
* [System Testing Results](#system-testing-results)

***

## Per-node-Logs

| Node | Logs | Issues |
|:---|:---|:---|
| eureka00 | **[2020/04/03] IB card is missing.** `lspci -v \| grep Mellanox` shows nothing. | * Failure count: 0 <br> * RAM frequency is 2667 instead of 2933 |
| eureka01 | [2020/04/20] Reboot due to GPU hang. | * Failure count: 0 |
| eureka02 | **[2020/04/21] Replaced RAM which fail test by health RAM on `eureka33`** | * Failure count: 0 <br> * Burn-in test failed |
| eureka03 |  | * Failure count: 0 |
| eureka04 | **[2020/05/13] Down unexpectedly.** <br> **[2020/05/14] Down unexpectedly.** <br> [2020/05/15] `Kernel: perf: interrupt took too long (2502>2500), lowering kernel.perf_event_max_sample_rate to 79000` <br> **[2020/05/26] Down unexpectedly.** <br> **[2020/06/19] Down unexpectedly.** <br> **[2020/06/22] Down unexpectedly.** <br> [2020/06/28] `kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0): Async event for bogus resource 0x1e8 ` <br> `kernel: MG_CPU[2818]: segfault at 0 ip 0000000000405e48 sp 00007fff55c688c0 error 4 in MG_CPU[400000+7000]` <br> **[2020/06/30] Down unexpectedly.** <br> **[2020/08/18] Down unexpectedly.** | * Failure count: 7 |
| eureka05 | [2020/04/06] Memory test passes (120Hr). <br> [2020/04/06] Marked online with the `testq` queue. <br> [2020/07/06] Replace MB with new one. <br> [2020/07/09] GPU replaced by EVGA RTX 2080 <br> [2020/07/13] Replace all RAMs with new ones. <br> [2020/07/17] Switch GPU back to 2080 super. <br> [2020/07/22] Switch from `maintenanceq` to `workq`. <br> [2020/07/23] `kernel: enzo.exe[17758]: segfault at 73f2cf8 ip 00007f942a8d756b sp 00007f942cdeb7b0 error 6 in libc-2.17.so[7f942a855000+f5000]` <br> `kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0): Async event for bogus resource 0x5ba` <br> **[2020/07/23] Down unexpectedly** <br> **[2020/07/25] Down unexpectedly** <br> **[2020/08/02] Down unexpectedly** <br> [2020/08/03] Reinstall hard wares and OS, started burn in test. <br> [2020/08/06] Burn in test passed, marked as `workq` <br> **[2020/08/12] Down unexpectedly.** | * Failure count: 5 <br> * Burn-in test failed |
| eureka06 | **[2020/04/11] Down unexpectedly.** <br> [2020/04/13] Check PSU line connection was good and reboot. <br>[2020/04/13] Correct `BOOTPROTO` in `/etc/sysconfig/network-scripts/ifcfg-enp4s0` from `dhcp` to `static`. Not sure if it was related to the system crash on 04/11 but note that only nodes 06 and 09 had this incorrect network setup and both nodes crashed on 04/11). <br> **[2020/04/26] Down unexpectedly.** <br> **[2020/05/04] Down unexpectedly.** <br> **[2020/05/17] Down unexpectedly.** <br> [2020/06/05] Clean and reinstall all component. Reboot with only 16G memory. <br> [2020/07/14] Reboot with new RAMs in total 128 G memory. <br> [2020/07/17] Marked as `workq` <br> **[2020/08/17] Down unexpectedly.** | * Failure count: 5 |
| eureka07 |  | * Failure count: 0 <br> * Large CPU temperature oscillation <br> * Burn-in test failed |
| eureka08 | **[2020/05/11] Down unexpectedly.** <br>[2020/07/08] Reboot due to slow CPU performance (back to normal after that). | * Failure count: 1 |
| eureka09 | **[2020/04/11] Down unexpectedly.** <br>[2020/04/13] Check PSU line connection was good and reboot. <br>[2020/04/13] Correct `BOOTPROTO` in `/etc/sysconfig/network-scripts/ifcfg-enp4s0` from `dhcp` to `static`. Not sure if it was related to the system crash on 04/11 but note that only nodes 06 and 09 had this incorrect network setup and both nodes crashed on 04/11). <br> **Down unexpectedly while running `gamer`** | * Failure count: 2 |
| eureka10 | [2020/04/21]error messages: `BUG: Bad page map in process gamer pte:8000001e2820a867 pmd:1d7e0c1067` and `NMI watchdog: BUG: soft lockup - CPU#9 stuck for 22s! [gamer:70948]`. <br> [2020/04/21] Reboot by hand. <br> **[2020/05/13] Replaced RAM which fail test by health RAM on `eureka21`** | * Failure count: 1 <br> * Large CPU temperature oscillation |
| eureka11 | **[2020/04/21] Replaced RAM which fail test by health RAM on `eureka33`.** <br>**[2020/04/24] Down unexpectedly.** <br>**[2020/04/25] Down unexpectedly.** <br>**[2020/04/27] Down unexpectedly.** <br>**[2020/05/16] Down unexpectedly.** <br> [2020/05/16] Kernel: perf: interrupt took too long (3133>3131), lowering kernel.perf_event_max_sample_rate to 63000 <br> **[2020/05/19] Down unexpectedly.** <br> [2020/05/19] Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x4d7 <br>**[2020/06/08] Down unexpectedly, tune memory speed to 2666 MHz cause it was using different memory.** <br> [2020/06/08] Clean and reinstall all components. Reboot with only 16G memory. <br> [2020/07/14] Reboot with new RAMs in total 128 G memory. <br> [2020/07/17] Marked as `workq` <br> **[2020/07/20] Down unexpectedly.** <br> [2020/07/20] `kernel: gamer (6552): Using mlock ulimits for SHM_HUGETLB is deprecated` <br> `kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0): Async event for bogus resource 0x16e` <br> `pbs_mom: LOG_ERROR::sys_copy, command '/usr/bin/scp -rpB /var/spool/TORQUE/spool/5636.eureka00.gpucluster.calab.OU jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/plummer/gamer.o5636' failed with status=1, giving up after 4 attempts <br> pbs_mom: LOG_ERROR::req_cpyfile, Unable to copy file /var/spool/TORQUE/spool/5636.eureka00.gpucluster.calab.OU to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/plummer/gamer.o5636` <br> **[2020/07/22] Down unexpectedly.** <br> **[2020/07/24] Down unexpectedly.** <br> **[2020/07/24] Down unexpectedly.** <br> [2020/07/27] Replace MB. <br> [2020/07/28] `kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0): Async event for bogus resource 0x1ab` <br> [2020/07/30] `kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0): Async event for bogus resource 0x31b` <br> **[2020/07/30] Down unexpectedly while running gamer.** <br> **[2020/07/30] Down unexpectedly while running `python yt_scrip`** <br> **[2020/07/30] Down unexpectedly while running `python` plot** <br> **[2020/08/02] Down unexpectedly.** <br> [2020/08/05] Replaced RAM and reinstall hard wares and OS, start burn in test.  <br> [2020/08/10] Burn in test passed, marked as `workq` <br> **[2020/08/11] Down unexpectedly twice during running `gamer`.** <br> [2020/08/12] Replaced IB card with `eureka26` <br> **[2020/08/12] Down unexpectedly during running `gamer`.** <br> **[2020/08/14] Down unexpectedly while running nothing** <br> [2020/08/17] Reboot with replace GPU to EVGA RTX 2080. | * **Failure count: 21** |
| eureka12 |  | * Failure count: 0 <br> * Freeze frequently before switching CPU with eureka33 |
| eureka13 | **[2020/04/13] Down unexpectedly.** <br> **[2020/04/13] Could not reboot, boot button on motherboard and rack are not response. Reinsert RAM didn't help. Reset BIOS didn't help** <br> [2020/06/05] Replaced motherboard, clean and reinstall all components. Reboot with only 16G memory. <br> [2020/07/14] Reboot with new RAMs in total 128 G memory. <br> [2020/07/17] Marked as `workq` <br> **[2020/07/24] Down unexpectedly.** | * Failure count: 2 |
| eureka14 | **[2020/05/13] Replaced RAM which fail test by health RAM on `eureka21`** | * Failure count: 1 |
| eureka15 | **[2020/04/07] Down unexpectedly. Marked offline** <br>[2020/04/08] The connection of PSU lines are good. Reboot with reinsert memories. <br>[2020/04/20] Reboot due to GPU hang. <br> **[2020/05/13] Replaced RAM which fail test by health RAM on `eureka21`** | * **Failure count: 3** |
| eureka16 | **[2020/04/01] Down unexpectedly.** <br>[2020/04/06] The connection of PSU lines are good. Reboot with reinsert memories. <br>**[2020/05/15] Down unexpectedly.** <br> [2020/05/17] `Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x328` <br> **[2020/05/19] Down unexpectedly.** <br> **[2020/05/20] Down unexpectedly.** <br>**[2020/06/10] Down unexpectedly.** <br> [2020/06/12] Clean and reinstall all components. | * Failure count: 6 |
| eureka17 | **[2020/04/17] Down unexpectedly** <br>[2020/04/17] The connection of PSU lines are good. Boot directly. <br> [2020/06/02] `Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x16b` <br>**[2020/06/05] Down unexpectedly.** <br> [2020/07/15] kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0): Async event for bogus resource 0x19ae. <br> `[2020/07/17] kernel: python invoked oom-killer: gfp_mask=0x280da, order=0, oom_score_adj=0` <br> **[2020/07/17] Down unexpectedly.** | * Failure count: 3 |
| eureka18 | **[2020/05/13] Replaced RAM which fail test by health RAM on `eureka21`** | * Failure count: 0 |
| eureka19 |  | * Failure count: 0 |
| eureka20 |  | * Failure count: 0 |
| eureka21 |  | * Failure count: 0 |
| eureka22 |  | * Failure count: 0 |
| eureka23 | **[2020/05/04] Replace RAMs fail memtest with health ones from `eureka33`(P000258)** | * Failure count: 1 |
| eureka24 | **[2020/03/??] IB port_rcv_errors overflow.** `ibdiagnet` shows `port_rcv_errors : 65535 (overflow)`. <br>[2020/06/13] Reboot to enable NUMA. | * Failure count: 1 <br> * Burn-in test failed |
| eureka25 | **[2020/04/02] Down unexpectedly.** <br>[2020/04/06] The connection of PSU lines are good. Reboot with reinsert memories. <br> **[2020/04/07] Down unexpectedly. Marked offline** <br> **[2020/04/19] Down unexpectedly.** <br> [2020/04/20] Reboot with check PSU connect(good connection) and reinsert RAM. <br> **[2020/04/28] Down unexpectedly during memory test.** <br> **[2020/04/28] Down unexpectedly during memory test.** <br> **[2020/04/29] Down unexpectedly during memory test.** <br> **[2020/05/04] Replace RAMs fail memtest with health ones from `eureka33`(P000264, P000268)** <br> **[2020/05/06] Down unexpectedly** <br> [2020/06/02] Replaced motherboard, clean and reinstall all components. Reboot with only 16G memory. <br> [2020/07/14] Reboot with new RAMs in total 128 G memory. <br> [2020/07/17] Marked as `workq` <br> **[2020/08/12] Down unexpectedly while nothing running.** | * **Failure count: 9** |
| eureka26 | <br> **[2020/05/04] Replace RAMs fail memtest with health ones from `eureka33`(P000262, P000263)** <br> [2020/06/02] kernel: gamer (62304): Using mlock ulimits for SHM_HUGETLB is deprecated <br> `kernel: pcieport 0000:00:03.1: AER: Corrected error received: id=0000` <br> `kernel: pcieport 0000:00:03.1: PCIe Bus Error: severity=Corrected, type=Data Link Layer, id=0019(Transmitter ID)` <br> `kernel: pcieport 0000:00:03.1:   device [1022:1453] error status/mask=00001000/00006000` <br> `kernel: pcieport 0000:00:03.1:    [12] Replay Timer Timeout` <br> **[2020/06/05] Down unexpectedly.** <br> **[2020/06/06] Hot crash due to the pump power was not connected** | * Failure count: 3 |
| eureka27 |  | * Failure count: 0 |
| eureka28 |  | * Failure count: 0 |
| eureka29 | **[2020/05/13] Down unexpectedly.** <br> [2020/05/13] `Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x8d5` | * Failure count: 2 |
| eureka30 |  | * Failure count: 0 |
| eureka31 |  | * Failure count: 0 |
| eureka32 | [2020/04/24] Switch from `workq` to `titanxq`. <br>**[2020/05/01] GPU failed.** Error messages: `NVRM: GPU 0000:41:00.0: GPU has fallen off the bus. ... NVRM: A GPU crash dump has been created. If possible, please run#012NVRM: Nvidia-bug-report.sh as root to collect this data before#012NVRM: the NVIDIA kernel module is unloaded.` <br>[2020/05/04] Reboot due to the GPU failure event on 05/01. <br> [2020/05/25] `nvidia-smi` shows `Unable to determine the device handle for GPU 0000:41:00.0: GPU is lost. Reboot the system to recover this GPU`. <br>[2020/06/10] Disable MPS for tensorflow since stream callbacks are not supported on pre-Volta MPS clients. | * Failure count: 0 |
| eureka33 | **[2020/03/26] One Titan X GPU is missing.** `/software/cuda/10.2/NVIDIA_CUDA-10.2_Samples/1_Utilities/deviceQuery/deviceQuery` shows `Detected 1 CUDA Capable device(s)` but `nvidia-smi -q` reports `Attached GPUs : 2`. <br>[2020/03/27] Marked offline. <br> [2020/04/06] The missing Titan X GPU is back by setting `export CUDA_VISIBLE_DEVICES=0,1` in `/etc/rc.local` and reboot. <br>[2020/04/06] Marked online with the `testq` queue. Begin Burn-in test. <br>**[2020/04/06] Down unexpectedly and immediately after initiating the burn-in test.** Switch the power input to an isolated 15A plug and reboot. <br>**[2020/04/23] Down unexpectedly.** <br>**[2020/04/24] Down unexpectedly.** <br>[2020/06/03] Clean and reinstall all components. Reboot with only 16G memory. <br>**[2020/06/10] Down unexpectedly.** <br>[2020/06/10] Disable MPS for tensorflow since stream callbacks are not supported on pre-Volta MPS clients. <br>**[2020/06/10] Down unexpectedly.** <br> [2020/06/11] Replace motherboard | * Failure count: 5 <br> * One memory stick is missing <br> * One memory slot malfunctioned before switching CPU with eureka12 <br> * Burn-in test failed |
| tumaz    |  | * Failure count: 0 |
| ironman  | Synchronize with pool.ntp.org | * Failure count: 0 |
| eater    | Synchronize with pool.ntp.org | * Failure count: 0 |

## System-wide Logs

| Time | Logs |
|:---|:---|
| 2020/04/05, 13:04 | Switch to `testq` on nodes 02, 03, 04, 06, 07, 11, 24, 31, 32 for the burn-in test. |
| 2020/04/06, 12:27 | Install `dulwich`. |
| 2020/04/10, 18:19 | Replace power strips on nodes "03, 05, 06 (strip 03)", "14, 15, 16 (strip 11)", and "24, 25, 26 (strip 07)". |
| 2020/04/10, 20:10 | Install `ffmpeg`. |
| 2020/04/23, 16:50 | Upgrade `yt` from `3.5.1` to `3.6.0`. |
| 2020/04/25, 17:50 | Install `girder-client`. |
| 2020/05/06, 11:46 | Install `cudnn-10.1-linux-x64-v7.6.5.32`. |
| 2020/05/06, 16:42 | Reinstall `h5py` to use `/software/hdf5/1.10.6`. |
| 2020/05/25, 12:05 | Internet connect broke. |

## System Testing Results
### [[ Burn-in Test | System-Log:-Burn-In-Test ]]
### [[ RAM Test | System-Log:-RAM-Test ]]


<br>

## Links
* [[ Home Page | Home ]]
