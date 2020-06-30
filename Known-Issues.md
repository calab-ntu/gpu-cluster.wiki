* ```
   [system] Failed to activate service 'org.freedesktop.login1': timed out.
  ```
  This failure will slow down the system. After boot up system, check `/var/log/messages` first to see if this problem occurred. If yes, reboot.
* ```
   mcelog : AMD Processor family 23: mcelog does not support this processor. Please use the edac_mce_amd module instead.
  ```
* ```
   Kernel: perf: interrupt took too long (2502>2500), lowering kernel.perf_event_max_sample_rate to 79000
  ```
* ```
   Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x4d7
  ```
* ```
   kernel: gamer (62304): Using mlock ulimits for SHM_HUGETLB is deprecated
   kernel: pcieport 0000:00:03.1: AER: Corrected error received: id=0000
   kernel: pcieport 0000:00:03.1: PCIe Bus Error: severity=Corrected, type=Data Link Layer, id=0019(Transmitter ID)
   kernel: pcieport 0000:00:03.1: device [1022:1453] error status/mask=00001000/00006000
   kernel: pcieport 0000:00:03.1: [12] Replay Timer Timeout
  ```
* `nvidia-smi` shows
  ```
   Unable to determine the device handle for GPU 0000:41:00.0: GPU is lost. Reboot the system to recover this GPU
  ``` 
* ```
   kernel: MG_CPU[2818]: segfault at 0 ip 0000000000405e48 sp 00007fff55c688c0 error 4 in MG_CPU[400000+7000]
  ```
