### ! This page is still WIP !

**Disclaimer:** Layers are maintained by the developer team. If you still find you need to do a layer update yourself, this is a rough guide to follow. Problems typically encountered during this process are detailed on a [[separate page|common layer update problems]].

## Step-by-step guide
1. Update?
1. Perform HidaV Init to ensure a valid build environment for testing:  
`. ./hidav-init.sh .`
1. Switch to layer-update branch:  
`git checkout layer-update`  
You may check success of this by:  
`git branch`  
1. Run the update script in HidaV's directory:  
`./update-layers.sh`  
You may check the changes by running:  
`git submodule`  
Layers that have been changed will be marked by a '+'.  
    
    **Warning:**  
    Do not run HidaV Init (again) at this point!  
    Doing so would initialize all submodules in the state that was last checked in, thereby rewinding the changes made by the layer update.  
1. Testing the update is *very* much recommended, as layer updates tend to break builds:  
`bitbake -k hydraip-devimage hydraip-image hidav-bootable-sdcard`  
Specifying '-k' is recommended to ensure the build will not be aborted as soon as errors are encountered, but continued as long as any tasks remain that can be built independently.  
You may, of course, specify all targets you wish to test.  
1. After fixing all problems all changes should be added (if applicable), committed and pushed (again, if applicable).
1. Finally, the layer-update branch should be merged into the master:  
`git checkout master`  
`git merge layer-update`

**Note:** As all changes are made on a dedicated, separate branch, it is possible to make extra commits at any point. This may be used to enable several developers to "repair" the build silmutanously.