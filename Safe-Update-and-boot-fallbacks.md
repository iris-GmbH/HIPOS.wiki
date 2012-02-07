## DESIGN DOCUMENT - THIS STUFF IS NOT YET IMPLEMENTED

HidaV provides a distinct image update procedure and implements fallback mechanisms to provide safe in-field updates of kernel and root fs images.

To provide for a safe update there are two image partitions each, for both the kernel and the root file system. Every time at system start-up the boot loader determines which kernel and which root FS are most current and are healthy. This way only sane images are booted.

The information on image freshness and image sanity is stored redundantly in boot info blocks in a separate partition. If there is no information at all then the boot loader defaults with booting kernel #1, rootfs #1.

<img src="https://docs.google.com/drawings/pub?id=1P7886p0_DM3hhUtVNVo4lAhfNaR-uSWnLLyqqggQchM&w=864&h=623" />

When installing an update the update procedure writes the new image in the partition that was not currently booted by the boot loader. After the update succeeded an additional info block is written which qualifies the newly written partition being the most current. Info block writes work in an "append only" fashion so there always is at least one valid boot info block.
