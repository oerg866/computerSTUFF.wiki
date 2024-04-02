# References

* Jan Steunebrink's page http://www.steunebrink.info/amd5x86.htm
* SGS-THOMSON Common 486 Socket implementation: https://www.ardent-tool.com/CPU/docs/ST/486_5x86/4193.pdf
* VL-Bus 2.0 Standard: http://bitsavers.trailing-edge.com/pdf/vesa/VLB/VL_Bus_2.0_199311.pdf.PDF

# Signals

![image](https://github.com/oerg866/computerSTUFF/assets/1124157/77235b28-57eb-4ef2-825b-f7b2050f2f26) *Diagram by SGS-THOMSON*

These signals must be connected properly:

* **WB/WT# (B13)**: High level at boot puts L1 cache in WB mode.

  Connect to VCC for WB if you can't find this jumper.

* **HITM# (A12):** CPU output to signal that a modified line has been hit.

  This might have **2 (two) jumpers**!

  * To the chipset's HITM# input
  * To the WBACK signal on the VESA Local Bus connector (important, else there will be invalid data on every cache miss!)

* **INV (A10)**: CPU input to invalidate a cache line.

  * Jumper to connect it to INV output of the chipset.

* **CACHE# (B12)**: CPU output to indicate cacheability of the bus cycle.

  * Jan Steunebrink writes: 

    > If there is a jumper for this signal, it will connect to the CACHE# input of the chipset, but there are WB chipsets that don't use this signal.

Verify with a multimeter where these signals go. They should go to jumper headers, which may be unpopulated.

# BIOS

The BIOS must support write-back CPUs and program the chipset properly for write-back mode. Otherwise your CPU will start in WB mode, but the chipset might not be aware of this.

This will inevitably lead to data corruption on the bus, such as:

* Freezing when booting DOS, especially from floppy
* Corrupted directory listings
* `File allocation table bad` errors
* Problems writing certain files to floppy disks