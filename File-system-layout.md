# Root file system and writable root overlay
HidaV uses a read-only root file system (squashfs). On top of the r/o squashfs we provide a writable AUFS overlay so users can change and extend the system, e.g. by installing additional software packages.

The HidaV package `rootfs-overlay` implements this functionality.

AUFS is a transparent file system (see http://aufs.sourceforge.net/). In contrast to other, opaque file systems you can see "through" the AUFS layer when AUFS was mounted on top of another FS. AUFS does copy-on-write, so every time a file is created or changed, AUFS will "copy up" the changes into the AUFS layer. When a file is deleted, AUFS will track this with a "whiteout", so the file from the FS below will disappear in the AUFS layer.

<img src="https://docs.google.com/drawings/pub?id=1V3xF-gl3_lCFa9oL2gxxKsPzDG3lwMCP1okaK5hFmjs&w=692&h=369">

The AUFS data is stored in UBIFS on the `application_fs` flash partition. It is mounted very early at boot time using the script `mount-rootfs-overlay.sh` from the `rootfs-overlay` HidaV OE package. So after system startup you will have a writable root fs. 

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