This document is intended as a guide for integrating new BSP layers. 

### Integrate the submodule
1. Go to Github and get the URL (Git Read-Only) to the submodule in question. 
2. Add the submodule by going into HIPOS's main directory and executing:  
`git submodule add <URL>`

### Update `hipos-init.sh` in HIPOS's main directory
Add the new layer(s) in `update_bblayers_conf()`.

### Update `update-layers.sh` in HIPOS's main directory
Add the new layer(s).

### Update `local.conf`
1. Go to `build/conf` in HIPOS's main directory.
2. Amend the comment showing available machine options for use with HIPOS. It should always be up to date.  
3. Optional: The value assigned to `MACHINE` determines HIPOS's default machine. Change this only if appropriate.

### Update README.md in HIPOS's main directory
Simply add the new architecture as a supported platform. README should always be up to date.

### Commit and push your changes.

### Update the graphic showing the HIPOS layer stack
This file can be changed in Google docs and will then be updated automatically in pages referencing it via Google's "puplish to the web" option. It should always be kept up to date.

### Create new jobs on your CI server
If you run a Continuous Integration server (just as the HIPOS team does here at DFE) the you might want to update your CI jobs. More specifically, you might want to set up jobs to

1. download the package sources (interval; nightly)
2. build the world from scratch for the hardware platform just added (interval; nightly)
3. incremental build of the firmware for this hardware platform (triggered by every new check-in)

Remember to do revision control on your CI server configuration too, and check in your new jobs.

### Build (and fix)