# SoC startup, System boot, Boot device layout, and Bootloader commands

HidaV supports two modes of booting the system: NAND first, and SD/MMC first. Both modes will query a set of boot media in a pre-defined order. The boot mode selection is performed by setting a specific SoC pin (i.e. via DIP-switch or jumper). Booting from NAND is the system's default setting.

|  **NAND first**  | **SD/MMC first** |
|------------------|------------------|
| 1. NAND          | 1. SD/MMC        |
| 2. NANDi2c       | 2. SPI           |
| 3. MMC           | 3. UART          |
| 4. UART          | 4. EMAC          |

**HidaV uses a three-stage boot process when booting from NAND, and a four-stage boot process when booting from SD/MMC**

|  **NAND**        |       **SD/MMC** |
|------------------|------------------|
| 1. ROM Loader (fixed; part of the hardware) loads first stage u-boot from NAND | 1. ROM loader loads from SD/MMC |
| 2. first stage u-boot executes `run bootnand`, which loads kernel from NAND w/o delay | 2. first stage u-boot executes `run boot2nd`, which loads second stage u-boot  |
| 3. kernel initializes the system, mounts root fs, and starts init  | 3. second stage u-boot imposes a 5 sec boot delay, waits for key press to enter maintenance operation, then executes `run bootsd`, which loads the kernel from SD/MMC |
| | 4. kernel initializes the system, mounts root fs, and starts init |

NAND boot is used for everyday device operation. It is optimized for speed. SD/MMC boot is used for development and maintenance.

# NAND Flash Layout

NAND boot will start the "production" system.

**Important** : the boot loader partition **must** only **be accessed in BCH8 HW ECC** mode. Any other mode will cause the ROM loader to fail NAND boot. ROM Loader will read BCH8 ECC data only, data written in any other format will break NAND boot. The comfort script for flashing the boot loader from SD (see below) takes care of this.

The flash partitions are set up like this:
<img src="https://docs.google.com/drawings/pub?id=1CXcf7fuP4m6uZAkFEjvNosuYRNNhNq1J9gqroMLpnWc&w=1095&h=365" />

# SD / MMC

<table><tr><td> SD / MMC boot will start the "development" system. It consists of a (small) FAT partition which holds at least <code>MLO</code>, <code>u-boot-2nd.sd</code>, and <code>uImage</code>. If you want to (re-)flash the system from the boot loader (see "boot loader maintenance commands", below)you will also need <code>MLO.nand</code> and <code>rootfs.squashfs</code>. </td><td> <img src="https://docs.google.com/drawings/pub?id=1Vjv1zDPw-HXpBovI3PAHEGYbYACE3b-13AjtD8vVtog&w=509&h=337" /> </td> </tr> </table>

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
* `run flash_rootfs` - write file `rootfs.squashfs` from first FAT partition of SD/MMC to first rootfs partition of NAND
* `run flash_system` - run all three above commands