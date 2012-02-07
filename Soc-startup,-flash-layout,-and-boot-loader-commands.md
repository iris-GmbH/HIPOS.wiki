# SoC Startup and Boot Procedure

HidaV supports two modes of booting the system: NAND first, and SD/MMC first. Both modes will query a set of boot media in a pre-defined order. The boot mode selection is performed by setting a specific SoC pin (i.e. via DIP-switch or jumper). Booting from NAND is the system's default setting.

| **Boot mode setting** | **1st Boot device** | **2nd Boot device** | **3rd Boot device** | **4th Boot device** |
|-----------------------|---------------------|---------------------|---------------------|--------------------------|
| **NAND first**        | 1. NAND    | 2. NANDi2c | 3. SD/MMC | 4. UART |
| **SD/MMC first**      | 1. SD/MMC  | 2. SPI     | 3. UART   | 4. EMAC |

The ROM loader will commence system startup from the first valid boot device identified. Please consult Texas Instruments' Technical Reference Manual on how a boot device is identified valid. 


**HidaV uses a three-stage boot process when booting from NAND, and a four-stage boot process when booting from SD/MMC.**

| **NAND boot**    |  **SD/MMC boot** |
|------------------|------------------|
| 1. ROM Loader (fixed; part of the hardware) loads first stage u-boot (`MLO.nand`) from NAND | 1. ROM loader loads file `MLO` from first FAT partition of SD/MMC |
| 2. first stage u-boot executes `run bootnand`, which loads kernel (`uImage`) from NAND w/o delay | 2. first stage u-boot executes `run boot2nd`, which loads second stage u-boot (file `u-boot-2nd.sd`) from first FAT partition of SD/MMC |
| 3. kernel initializes the system, mounts root fs, and starts init  | 3. second stage u-boot imposes a 5 sec boot delay, waits for key press to enter maintenance operation, then executes `run bootsd`, which loads the kernel (file `uImage`) from SD/MMC |
| | 4. kernel initializes the system, mounts root fs, and starts init |

NAND boot is used for everyday device operation. It is optimized for speed. SD/MMC boot is used for development and maintenance.

# NAND Flash Layout

NAND boot will start the "production" system.

**Important** : the boot loader partition **must** only **be accessed in BCH8 HW ECC** mode. Any other mode will cause the ROM loader to fail NAND boot. ROM Loader will read BCH8 ECC data only, data written in any other format will break NAND boot. The comfort script for flashing the boot loader from SD (see below) takes care of this.

The flash partitions are set up like this:
<img src="https://docs.google.com/drawings/pub?id=1CXcf7fuP4m6uZAkFEjvNosuYRNNhNq1J9gqroMLpnWc&w=1095&h=365" />

<table>
<tr><td> <code>mtd0</code> </td><td> The boot loader is a NAND-enabled U-Boot with a TI ROM Loader header (which adds a basic LENGTH and LOAD ADDR prefix to the binary). It resides in raw flash and must be at offset 0x00 in order for the ROM loader to find it. </td></tr>
<tr><td> <code>mtd1</code> </td><td> The boot configuration helps the boot loader to determine which kernel to boot and which root fs to tell the kernel to use. See [[Safe Update and boot fallbacks]] for more information. </td></tr>
<tr><td> <code>mtd2</code>, <code>mtd3</code> </td><td> There are two kernel partitions to enable safe kernel upgrades in the field. The kernels reside in raw flash, too.  </td></tr>
<tr><td> <code>mtd4</code>, <code>mtd5</code> </td><td> These two partitions hold a read-only root file system. Having two partitions enables us to do safe field upgrades as well to "cast" a writable overlay root of one partition into a squashfs and write it to the other partition. </td></tr>
<tr><td> <code>mtd6</code> </td><td> The file system on this partition stores AUFS diff data of the writable overlays. </td></tr> </table>

### Partition definition in kernel and boot loader

* Kernel MTD partition tables for TI's 8148 platform are defined in the linux kernel source tree at `arch/arm/mach-omap2/board-ti8148evm.c`. 
* The HidaV layer maintains its patch to the file mentioned above (which introduces HidaV's partition layout) at `meta-hidav/recipes-extension/linux/files/hidav-flash-partition-settings-ti814x.patch`
* U-boot only uses offsets to kernel and root fs in its compiled-in boot script; see `include/configs/ti8148_evm.h` in the U-Boot source tree. 
* HidaV's patch to introduce our specific scripts and offsets to U-Boot is at `meta-hidav/recipes-extension/u-boot/files/hidav-uboot-default-settings.patch`

### More information on how the partitions are used

* [[Safe Update and boot fallbacks]] has imformation about how HidaV determines which kernel / root FS to boot, and how safe upgrades are performed. 
* [[File system layout]] describes how the root FS and application FS partitions are used to provide root fs snapshot capability.

# SD / MMC

<table><tr><td> SD / MMC boot will start the "development" system. It consists of a (small) FAT partition which holds at least <code>MLO</code>, <code>u-boot-2nd.sd</code>, and <code>uImage</code>. If you want to (re-)flash the system from the boot loader (see "boot loader maintenance commands", below) you will also need <code>MLO.nand</code> and <code>rootfs.squashfs</code>. </td><td width="40%" height="100%"> <img src="https://docs.google.com/drawings/pub?id=1Vjv1zDPw-HXpBovI3PAHEGYbYACE3b-13AjtD8vVtog&w=339&h=225" /> </td> </tr> </table>

# The Bootloader

HidaV uses u-boot in combination with patches from Texas Instruments for booting. U-boot's build process has been modified for HidaV. When built, there are 3 build artifacts:

* `MLO`, which is the first level SD/MMC u-boot
* `u-boot-2nd.sd`, the second stage SD/MMC u-boot
* `MLO.nand`, which is the first level NAND u-boot

**None of our boot loaders support persistent environments.** Persistent environments are a compile-time option. We don't use it. This means that if you change something in the boot environment, e.g. in the boot scripts, you will be unable to save your changes. Changes will not survive a reboot. If you would like to add commands / scripts of your own the preferred way is to add them to the sources.

## SD boot: Boot loader maintenance mode commands

When booting from SD the boot loader will wait up to 5 seconds for data traffic on the first serial port. Upon key press it will enter command line mode and the boot countdown will stop. Apart from the standard u-boot commands (which you can print out by typing `help` at the prompt) HidaV u-boot has some comfort scripts compiled in; these are part of HidaV's OpenEmbedded u-boot recipe. Type `printenv` at u-boot's command prompt to see predefined scripts and environment.

You can start a script by issuing `run [scriptname]`, e.g. `run bootnand`.

These scripts are:

* `run flash_uboot` - write file `MLO.nand` from first FAT partition of SD/MMC to first bootloader partition of NAND (the script also takes care of entering BCH8 ECC mode before writing to NAND, and leaving this mode (for Hamming HW ECC) after write is finished)
* `run flash_kernel` - write file `uImage` from first FAT partition of SD/MMC to first kernel partition of NAND
* `run flash_rootfs` - write file `hidav-root-fs.squashfs` from first FAT partition of SD/MMC to first rootfs partition of NAND
* `run flash_system` - run all three above commands