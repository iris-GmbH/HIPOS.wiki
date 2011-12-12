# SoC startup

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

# The Bootloader

HidaV uses u-boot in combination with patches from Texas Instruments for booting. U-boot's build process has been modified for HidaV, and there 
Our bootloader does not support a

## SD boot: Boot loader maintenance mode commands

When booting from SD the boot loader will wait up to 5 seconds for data traffic on the first serial port. Upon key press it will enter command line mode and the boot countdown will stop. Apart from the standard u-boot commands (which you can print out by typing `help` at the prompt) HidaV u-boot has some comfort scripts compiled in; these are part of HidaV's OpenEmbedded u-boot recipe. Type `printenv` at u-boot's command prompt to see predefined scripts and environment.

# 