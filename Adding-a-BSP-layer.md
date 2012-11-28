This document is intended as a guide for integrating new BSP layers. 

### Intregrate the submodule
1. Go to Github and get the URL (Git Read-Only) to the submodule in question. 
2. Add the submodule by going into HidaV's main directory and executing:  
`git submodule add <URL>`

### Update `hidav-machine.sh` in HidaV's main directory
1. Determine the new machine name. It is defined by the name of the conf-file found in the new layer.
2. Update hidav-machine.sh accordingly:  
    Amend the usage message in `usage()`. It should always be up to date.  
    Add the new machine in `xtract_current()` and `set_new()`

### Update `hidav-init.sh` in HidaV's main directory
Add the new layer(s) in `update_bblayers_conf()`.

### Update `update-layers.sh` in HidaV's main directory
Add the new layer(s).

### Update `local.conf`
1. Go to `build/conf` in HidaV's main directory.
2. Amend the comment showing available machine options for use with HidaV. It should always be up to date.  
3. Optional: The value assigned to `MACHINE` determines HidaV's default machine. Change this only if appropriate.

### Update README.md in HidaV's main directory
Simply add the new architecture as a supported platform. README should always be up to date.

### Commit and push your changes.

### Update the graphic showing the HidaV layer stack
This file can be changed in Google docs and will then be updated automatically in pages referencing it via Google's "puplish to the web" option. It should always be kept up to date.

### Create new jobs on your CI server
If you run a Continuous Integration server (just as the HidaV team does here at DFE) the you might want to update your CI jobs. More specifically, you might want to set up jobs to

1. download the package sources (interval; nightly)
2. build the world from scratch for the hardware platform just added (interval; nightly)
3. incremental build of the firmware for this hardware platform (triggered by every new check-in)

Remember to do revision control on your CI server configuration too, and check in your new jobs.

### Build (and fix)