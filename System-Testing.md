## Temperature Test
WIP

## RAM Test
0. insert the boot USB and target RAM
1. boot to BIOS
   1. Check memory frequency. 2933MHz
   2. Set boot USB as the first priority boot device.

2. Start memory test
   *  centOS7 install USB <br>
      `Trubleshooting` -> `Run a memory test`
   *  Memtest86 USB
      1. `config` -> `CPU` -> `parallel`
      2. `start test`

3. After test
   *  centOS7
      1. Press `esc` to end test.
      2. Record number of errors.
      3. Reboot to BIOS and check memory frequency. 2933 MHz
   *  Memtest86 USB
      1. Save report of test and record result.
      2. Reboot to BIOS and check memory frequency. 2933 MHz

## Burn-in Test
WIP

## MPI Bandwidth Test
WIP

## HD Test
WIP

## GAMER Performance Test
WIP


<br>

## Links
* [[Home Page | Home ]]