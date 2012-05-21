## DESIGN DOCUMENT - THIS STUFF IS NOT YET IMPLEMENTED

HidaV provides a distinct image update procedure and implements fallback mechanisms to provide safe in-field updates of kernel and root fs images.

To provide for a safe update there are two image partitions each, for both the kernel and the root file system. Every time at system start-up the boot loader determines which kernel and which root FS are most current and are healthy. This way only sane images are booted.

The information on image freshness and image sanity is stored redundantly in a ring buffer in a separate partition. If there is no information at all then the boot loader defaults with booting the kernel and rootfs from their first partitions, correspondingly.

When installing an update the update procedure writes the new image in the partition that was not currently booted by the boot loader. After the update succeeded an additional boot config block is written qualifying the new partition for the one to boot. Boot config blocks are appended to a ring buffer, so the last valid configuration is never overwritten. The new configuration is qualified by it's epoch value.

<img src="https://docs.google.com/drawings/pub?id=1P7886p0_DM3hhUtVNVo4lAhfNaR-uSWnLLyqqggQchM&w=864&h=623" />

One boot config is stored per erase block at the start of the erase block.
A boot config block consists of:

* 4 bytes "magic" value: the ASCII chars 'B', 'o', 'o', 't', forming the string "Boot".
* An epoch value, determining this block's freshness. The most current block features the highest epoch
  value. Epochs start at 1.
* A time stamp value. This field is purely informational and is set to the time this block has been written 
  to the flash. It is in the standard Unix timestamp format, i.e. seconds since Jan 1 1970.
* Two boot info entries, one entry for each image type. The image types are "kernel" and "rootfs".

A boot info consists of:

* A portion, 13 bit, reserved for future use. Don't read from, or write to, this portion.
* A **p** bit marking the image's partition: 0 means the first, 1 the second partition.
* A **nB** bit marking the image as "this has been booted at least once". The bit is *negated*, so "0" means
  the image has been booted, and "1" means it hasn't. The reason for this has to do with the way NAND erases
  and NAND writes work. When a new boot info is generated, this bit is "1", i.e. "image has never been
  booted". The bit is set to "0" by the boot loader the first time the image is booted.
* A **nH** bit marking the image healthy. The **nH** bit is negated, just as the **nB** bit. When a new boot
  info is generated, this bit is "1", i.e. "image sanity unknown". The bit is set to "0" by the firmware
  after the first boot, and after the firmware is sure that it is sane (e.g. after some run time has
  passed).

## Workflow when installing a new image

When a new image (kernel or root FS) is installed (e.g. via the package manager using HidaV's `rootfs` or `kernel` packages) the following procedure applies:

1. Installer scripts determine which partition to use: the image is written to the partition which the
   system has currently not been booted into.
2. All the boot config blocks are read from the boot config partition. The most recent epoch is calculated 
   from the epoch values.
3. A new boot info is generated marking the new partition to use. **nB** and **nH** of the newly 
   written image are set to  "1". The new boot info is merged into the boot config block; the block's
   epoch value is increased by 1.
4. This new boot config block is then written to the NAND erase block block *after* the most current 
   boot config (modulo the number of erase blocks in the boot config partition) in the NAND.

## Workflow when booting a new image for the first time
1. The boot loader determines which image combination (i.e. kernel + root fs) to boot. It reads all the 
   boot config blocks and determines the freshest epoch value. Boot info entries with **nB** == "0", **nH** 
   == "1" (image sanity fault) and with **nB** == "1", **nH** == "0" (illegal state) are discarded.
2. If **nB** == "1" in one or both boot info entries then **nB** is set to "0" by the boot loader.
3. The images are then booted.
4. After the firmware application has passed its self-tests (e.g. checking firmware CRC, or completing 
   automated integration and system tests), or after it ran a satisfying amount of time without crashing,
   the firmware marks itself sane. It determines the current boot config and modifies the corresponding
   boot info entry / entries by writing a "0" to the **nH** bit.
The new image is now the default known good image.

## Workflow for a regular boot
1. The boot loader determines which image combination (i.e. kernel + root fs) to boot. It reads all the 
   boot config blocks and determines the freshest epoch value. Boot info entries with **nB** == "0", **nH** 
   == "1" (image sanity fault) and with **nB** == "1", **nH** == "0" (illegal state) are discarded.
2. The remaining image combination with the freshest epoch is then booted.

## Linux Userspace Tools
HidaV provides Linux userspace tools for viewing and maintaining image health information. This tooling is e.g. used by the image update scripts.

    ### bootconfig - show and set boot configuration
    
    $ bootconfig help
      bootconfig - show and set HidaV boot configuration
      Usage:
      bootconfig                      Show current boot configuration
      bootconfig info                 Show detailed / raw boot config information
      bootconfig set-kernel <mtd>     Generate new boot configuration which sets <mtd>
                                       to contain the latest kernel image. Clear all flags.
                                       Write results to boot config partition.
      bootconfig set-rootfs <mtd>     Generate new boot configuration which sets <mtd>
                                       to contain the latest root FS image. Clear all flags.
                                       Write results to boot config partition.
      bootconfig set-kernel-healthy   Set currently used kernel healthy flag
      bootconfig set-rootfs-healthy   Set currently used rootfs healthy flag
    
    $ bootconfig
      epoch: 56677
      written: Mon Jan  2 01:07:41 UTC 2012
      image name      MTD   Flags
      kernel:          3     B H
      root fs:         5     B H
    
    $ bootconfig set-kernel mtd2
      Setting current kernel to mtd2 (kernel partition #0).
      Writing to NAND...
      epoch: 56678
      written: Wed Mar 28 14:33:53 UTC 2012
      image name      MTD   Flags
      kernel:          2     - -
      root fs:         4     B H
    
    $ bootconfig set-rootfs mtd4
      Setting current root FS to mtd4 (rootfs partition #0).
      Writing to NAND...
      epoch: 56679
      written: Wed Mar 28 14:34:15 UTC 2012
      image name      MTD   Flags
      kernel:          2     - -
      root fs:         4     - -
    
    $ bootconfig info
      There are 8 boot config blocks.
       ---
      Boot block #1
      epoch: 56679
      written: Wed Mar 28 14:34:15 UTC 2012
      image name      MTD   Flags
      kernel          2     - -
      root fs         4     - -
       ---
      Boot block #2
      epoch: 56676
      written: Mon Jan  2 00:05:10 UTC 2012
      image name      MTD   Flags
      kernel           2    - -
      rootfs           5    B H
       ---
    ...
       ---
      #4 NO MAGIC FOUND
       ---
    ...
       ---
      #6 BAD BLOCK
       ---
    ...
       ---
      Boot block #8
      epoch: 56678
      written: Wed Mar 28 14:33:53 UTC 2012
      image name      MTD   Flags
      kernel           3     B -
      rootfs           5     B H
