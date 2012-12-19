This page gives a short reference of workflows and best practices of the most common build and debug tasks when working with HidaV or OpenEmbedded in general.

# Initialize your build environment

## Prerequisites

**1. Build environment is set up**
If you did not set up your build environment and you need to start from scratch please work through [[Getting started]] first.

**2. A command shell is open in the repository root**

You cloned the HidaV repository in the first step, and you `cd`'d into the directory created.

**3. source `hidav-init.sh`**

The easiest way to stay up-to-date with your source tree and to initialize your build environment at the same time is to *source* the `hidav-init.sh` script. If you source the script you should provide one argument - the path of your HidaV repository. So run

`source hidav-init.sh .`

 \- or, if you prefer symmetry - 

`. hidav-init.sh .`

The script will respond:
<pre>
### Shell environment set up for builds. ###

You can now run 'bitbake <target>'

Common targets are:
[ ... ]
    meta-ide-support

You can also run generated qemu images with a command like 'runqemu qemux86'
</pre>

**Note** that this script will put you in the subdirectory `build/`. This is your work / scratch directory.

You're now ready to bitbake your first HidaV target.

# OE/Bitbake best practices

There are quite a few resources on the 'net that can help you with bitbake and openembedded. Some of them are:

* [[The OpenEmbedded Wiki|http://wiki.openembedded.org/]]
* [[The OpenEmbedded User Manual (by OpenEmbedded Team)|http://docs.openembedded.org/usermanual/usermanual.html]]
* [[OpenEmbedded Guide by Example (by Javi Roman)|http://www.kernel-labs.org/files/openembedded-guide/openembedded-guide.html]]

## Select a machine
The target machine is determined by the value assigned to `MACHINE` in `build/conf/local.conf`.
This configuration file is automatically generated from `build/conf/local.conf.template` and an optional file
`build/conf/private.conf` containing private settings.

The default machine should be set in the template, temporary changes should be made in private.conf. Available options are described in the template file.

You need to execute `hidav-init.sh` to apply your changes.

NOTE:
Do not make any changes in `build/conf/local.conf` itself as they will be discarded the next time `hidav-init.sh` is executed.

## build
`bitbake <target>`

This will build all dependencies of `<target>`, and then build `<target>` itself.

Some Examples:

* `bitbake u-boot` or `bitbake virtual/bootloader` will build all three HidaV boot loaders (see [[SoC startup, flash layout, and boot loader commands]])
* `bitbake virtual/kernel` will build a designated HidaV kernel
* `bitbake hydraip-image` will build a HidaV NAND rootfs (a read-only squashfs). "hydraip" is our internal project name; please excuse the confusion...
* `bitbake hydraip-devimage` will build a HidaV SD/MMC rootfs (`tar.gz` to be unzipped on the SD Card's ext4 partition). Again, "hydraip" is our internal project name; please excuse the (repeated) confusion.
* `bitbake hidav-bootable-sdcard` will provide a script at `tmp-eglibc/deploy/images/hidav/` which will build a bootable SDCard from the current build artifacts (boot loader, kernel, image, devimage). 

## clean
`bitbake -c cleansstate <target>`

This will remove all build artifacts and the complete source tree of `<target>`.