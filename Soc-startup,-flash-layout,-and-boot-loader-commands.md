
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
| 2. first stage u-boot loads kernel from NAND w/o delay | 2. first stage u-boot loads second stage u-boot  |
| 3. kernel initializes the system, mounts root fs, and starts init  | 3. second stage u-boot imposes a 5 sec boot delay, waits for key press to enter maintenance operation |
| | 4. kernel initializes the system, mounts root fs, and starts init |
