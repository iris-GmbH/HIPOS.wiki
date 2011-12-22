# Root file system and writable root overlay
HidaV uses a read-only root file system (squashfs). On top of the r/o squashfs we provide a writable AUFS overlay so users can change and extend the system, e.g. by installing additional software packages.

The HidaV package `rootfs-overlay` implements this functionality.

The top level root mount is a writable AUFS layer. Below that may be one or more readonly AUFS layers, and below this is the original root, a readonly squashfs. AUFS is a transparent file system (see http://aufs.sourceforge.net/). In contrast to other, opaque file systems you can see "through" the AUFS layer when AUFS was mounted on top of another FS. So if you mount an AUFS *on top of* your actual readonly root you will end up with a read/write root, where AUFS tracks all the changes to the original root file system.

AUFS does copy-on-write, so every time a file is created or changed, AUFS will "copy up" the changes into the AUFS layer. When a file is deleted, AUFS will track this with a "whiteout", so the file from the FS below will disappear in the AUFS layer.

<img src="https://docs.google.com/drawings/pub?id=1V3xF-gl3_lCFa9oL2gxxKsPzDG3lwMCP1okaK5hFmjs&w=692&h=369">

The AUFS data is stored in UBIFS on the `application_fs` flash partition. It is mounted very early at boot time, and it is un-mounted at shutdown time. So after system startup you will have a writable root fs, and before shutdown the system will be restored to its read-only root.

In the future this file system layout will be used to provide snapshot and rollback capabilities on HidaV.

## Package `rootfs-overlay`
The package consists of the mount/umount scripts

* `mount-rootfs-overlay.sh`
* `umount-rootfs-overlay.sh` 

as well as snapshot maintenance scripts

* tbd: not yet implemented

## Working with snapshots
tbd

## Casting a new squashfs from the current overlay into the spare rootfs partition
tbd

# Safe upgrades with fallback partitions
## kernel upgrade
tbd

## root fs upgrade
tbd

# Overlay Implementation details
All overlays reside in a dynamic UBIFS (default `application_fs` on `/dev/ubi0_0`) on a static UBI partition (default `/dev/ubi0`) inside a memory technology device partition (default `/dev/mtd5`).

HidaV supports multiple, stacked layers - this is how we provide snapshot functionality. Only the topmost layer is read/write. In the storage back-end (i.e. in UBIFS) `rootfs-overlay` uses the top level directory `rootfs` in which all the layers are maintained:

* `rootfs/0/` contains the first layer (always present)
* `rootfs/1` would contain the second layer, if present
* `rootfs/2` would contain the third layer, if present

In the above example `rootfs/2` would be the topmost layer and only `rootfs/2` would be writable.
