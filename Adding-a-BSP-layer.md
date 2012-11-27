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

### Create new jobs for Jenkins
The following jobs are needed:  

1. download sources
2. build from scratch
3. incremental build

Remember to check these scripts into svn.

### Build and fix