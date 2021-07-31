* ```
   [system] Failed to activate service 'org.freedesktop.login1': timed out.
  ```
  This failure will slow down the system. After booting the system, check `/var/log/messages` first to see if this problem occurs.
<br>*Solution*: reboot

* ```
   kernel: NVRM: GPU at PCI:0000:41:00: GPU-d0ae3a6d-5280-244c-4b33-0c603a504553
   kernel: NVRM: GPU Board Serial Number:
   NVRM: Xid (PCI:0000:41:00): 31, pid=6286, Ch 00000008, intr 00000000. MMU Fault: ENGINE GRAPHICS GPCCLIENT_T1_3 faulted @ 0x7fd7_654f5000. Fault is of type FAULT_PDE ACCESS_TYPE_VIRT_WRITE
  ```
This issue usually happens when a GPU code is terminated manually. It will cause the GPU to hang.
<br>*Solution*: (1) see [[GPU Hangs | Tips#gpu-hangs]], (2) reboot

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

* ```
   kernel: python invoked oom-killer: gfp_mask=0x280da, order=0, oom_score_adj=0
   kernel: python cpuset=/ mems_allowed=0-1
   kernel: CPU: 22 PID: 72686 Comm: python Kdump: loaded Tainted: P           OE  ------------   3.10.0-1062.el7.x86_64 #1
   kernel: Hardware name: To Be Filled By O.E.M. To Be Filled By O.E.M./X399 Phantom Gaming 6, BIOS P1.30 08/27/2019
  ```

* ```
   pbs_mom: LOG_ERROR::sys_copy, command '/usr/bin/scp -rpB /var/spool/TORQUE/spool/5636.eureka00.gpucluster.calab.OU jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/plummer/gamer.o5636' failed with status=1, giving up after 4 attempts
   pbs_mom: LOG_ERROR::req_cpyfile, Unable to copy file /var/spool/TORQUE/spool/5636.eureka00.gpucluster.calab.OU to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/plummer/gamer.o5636                                                                Jul 20 15:27:39 eureka11 pbs_mom: LOG_ERROR::sys_copy, command '/usr/bin/scp -rpB /var/spool/TORQUE/spool/5636.eureka00.gpucluster.calab.ER jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/plummer/gamer.e5636' failed with status=1, giving up after 4 attempts
   pbs_mom: LOG_ERROR::req_cpyfile, Unable to copy file /var/spool/TORQUE/spool/5636.eureka00.gpucluster.calab.ER to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/plummer/gamer.e5636
   pbs_mom: LOG_ERROR::req_cpyfile, #012#012Unable to copy file /var/spool/TORQUE/spool/5636.eureka00.gpucluster.calab.OU to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/plummer/gamer.o5636#012*** error from copy#012Host key verification failed.#015#012lost connection#012*** end error output#012Output retained on that host in: 
   /var/spool/TORQUE/undelivered/5636.eureka00.gpucluster.calab.OU#012#012Unable to copy file 
   /var/spool/TORQUE/spool/5636.eureka00.gpucluster.calab.ER to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/plummer/gamer.e5636#012*** error from copy#012Host key verification failed.#015#012lost connection#012*** end error output#012Output retained on that host in: 
   /var/spool/TORQUE/undelivered/5636.eureka00.gpucluster.calab.ER
   ```

* ```
   nvprof ./matrix_transpose
   ==15637== NVPROF is profiling process 15637, command: ./matrix_transpose
   ==15637== Warning: ERR_NVGPUCTRPERM - The user does not have permission to profile on the target device. See the following link for instructions to enable permissions and get more information: 
   https://developer.nvidia.com/ERR_NVGPUCTRPERM
   ==15637== Profiling application: ./matrix_transpose
   ==15637== Profiling result:
   No kernels were profiled.
   No API activities were profiled.
   ==15637== Warning: Some profiling data are not recorded. Make sure cudaProfilerStop() or cuProfilerStop() is called before application exit to flush profile data.
  ```
* ```
   kernel: pcieport 0000:00:03.1: AER: Corrected error received: id=0000
   kernel: pcieport 0000:00:03.1: PCIe Bus Error: severity=Corrected, type=Data Link Layer, id=0019(Receiver ID)
   kernel: pcieport 0000:00:03.1:   device [1022:1453] error status/mask=00000040/00006000
  ```
* ```
   kernel: traps: a.out[89599] general protection ip:4090b4 sp:7ffe6c084fa0 error:0 in a.out[400000+aa000]
  ```
* ```
   pbs_mom: LOG_ERROR::sys_copy, command '/usr/bin/scp -rpB /var/spool/TORQUE/spool/7172.eureka00.gpucluster.calab.OU jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/CDM/gamer.o7172' failed with status=1, giving up after 4 attempts
   pbs_mom: LOG_ERROR::req_cpyfile, Unable to copy file /var/spool/TORQUE/spool/7172.eureka00.gpucluster.calab.OU to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/CDM/gamer.o7172
   pbs_mom: LOG_ERROR::sys_copy, command '/usr/bin/scp -rpB /var/spool/TORQUE/spool/7172.eureka00.gpucluster.calab.ER jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/CDM/gamer.e7172' failed with status=1, giving up after 4 attempts
   pbs_mom: LOG_ERROR::req_cpyfile, Unable to copy file /var/spool/TORQUE/spool/7172.eureka00.gpucluster.calab.ER to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/CDM/gamer.e7172                                                                                                                                                      Aug 17 16:52:09 eureka04 pbs_mom: LOG_ERROR::req_cpyfile, #012#012Unable to copy file /var/spool/TORQUE/spool/7172.eureka00.gpucluster.calab.OU to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/CDM/gamer.o7172#012*** error from copy#012Host key verification failed.#015#012lost connection#012*** end error output#012Output retained on that host in: /var/spool/TORQUE/undelivered/7172.eureka00.gpucluster.calab.OU#012#012Unable to copy file /var/spool/TORQUE/spool/7172.eureka00.gpucluster.calab.ER to jared@eureka00.gpucluster.calab:/work1/jared/gamer-fork/bin/CDM/gamer.e7172#012*** error from copy#012Host key verification failed.#015#012lost connection#012*** end error output#012Output retained on that host in: /var/spool/TORQUE/undelivered/7172.eureka00.gpucluster.calab.ER
  ```
* FTR. HDF5 on `33` is malfunctioning with the error `Unable to create file (unable to lock file, errno = 37, error message = 'No locks available')`. Setting `export HDF5_USE_FILE_LOCKING=FALSE` fixes it, as suggested here: https://github.com/h5py/h5py/issues/1082. But I don’t know why.
* GPU freezes from time to time on all nodes. `/var/log/messages` shows 
  ```
  kernel: NVRM: Xid (PCI:0000:41:00): 31, Ch 00000019, intr 00000000. MMU Fault: ENGINE GRAPHICS GPCCLIENT_GCC faulted @ 0x7fc0_e2d4b000. Fault is of type FAULT_PDE ACCESS_TYPE_VIRT_READ
  ```
  Reference: https://devtalk.nvidia.com/default/topic/1058707/linux/will-the-fault_pde-access_type_read-bug-in-the-nvidia-driver-ever-be-fixed-/
  Useful info
  1. Uninstall driver: https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#package-manager-installation
  2. Uninstall driver: https://medium.com/@philliplakis/removing-nvidia-drivers-on-centos-7-for-upgrading-bf00a2a5f0df
  3. Package Manager Installation: https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#package-manager-installation
* Node 192.168.0.153 is unstable. Seg fault occurs frequently after running gamer for a few hours. In addition, system freezes from time to time
  ```
  Error message example: kernel:watchdog: BUG: soft lockup - CPU#4 stuck for 23s! 
  ```
* Low I/O bandwidth in the new storage system (~ 20 MB/s reported by @tseng)
* `eater` does not recognize user names