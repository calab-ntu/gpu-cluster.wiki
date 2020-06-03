* mcelog : AMD Processor family 23: mcelog does not support this processor. Please use the edac_mce_amd module instead.

| node | Issue |
|:-----|:------|
|eureka04| [2020/05/15] Kernel: perf: interrupt took too long (2502>2500), lowering kernel.perf_event_max_sample_rate to 79000 |
|eureka11| [2020/05/16] Kernel: perf: interrupt took too long (3133>3131), lowering kernel.perf_event_max_sample_rate to 63000 <br> [2020/05/19] Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x4d7 |
|eureka16| [2020/05/17] Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x328 |
|eureka17| [2020/06/02] Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x16b |
|eureka26| [2020/06/02] kernel: gamer (62304): Using mlock ulimits for SHM_HUGETLB is deprecated <br> kernel: pcieport 0000:00:03.1: AER: Corrected error received: id=0000 <br> kernel: pcieport 0000:00:03.1: PCIe Bus Error: severity=Corrected, type=Data Link Layer, id=0019(Transmitter ID) <br> kernel: pcieport 0000:00:03.1:   device [1022:1453] error status/mask=00001000/00006000 <br> kernel: pcieport 0000:00:03.1:    [12] Replay Timer Timeout                                |
|eureka29| [2020/05/13] Kernel: mlx5_core 0000:09:00.0: rsc_event_notifier:190:(pid 0):Async event for bogus resource 0x8d5 |
|eureka32| [2020/05/25] `nvidia-smi` shows `Unable to determine the device handle for GPU 0000:41:00.0: GPU is lost. Reboot the system to recover this GPU`. |
