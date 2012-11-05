**Disclaimer:** Layers are maintained by the developer team. If you still find you need to do a layer update yourself, this is a rough guide to follow. Problems typically encountered during this process are detailed on a [[separate page|common layer update problems]].

## Step-by-step guide
1. Perform HidaV Init to ensure a valid build environment for testing:  
`. ./hidav-init.sh .`
1. Switch to layer-update branch:  
`git checkout layer-update`  
You may check success of this by:  
`git branch`  
1. Make sure this branch is current:  
`git merge origin/master`
1. Run the update script in HidaV's directory:  
`./update-layers.sh`  
You may check the changes by running:  
`git status` 
    
    **Warning:**  
    Do not run HidaV Init (again) at this point!  
    Doing so would initialize all submodules in the state that was last checked in, thereby rewinding the changes made by the `update-layers.sh` script.  
1. Test the update, as layer updates tend to break builds:  
`bitbake -k hydraip-devimage hydraip-image hidav-bootable-sdcard`  
Specifying '-k' is recommended to ensure the build will not be aborted as soon as errors are encountered, but continued as long as any tasks remain that can be built independently.  
You may, of course, specify any selection of targets you wish to test.  
1. After fixing all problems add, commit, and push all changes. (At this point, pushing is optional. See Note below.)
1. Finally, merge the layer-update branch into the master and push:  
`git checkout master`  
`git merge layer-update`  
`git push`

**Note:** As all changes are made on a dedicated, separate branch (layer-update), it is also possible to make commits and pushes at any point without breaking the master branch. This may be used to enable several developers to "repair" the build silmutanously. Apart from that 'layer-update' is just a local branch, i.e. pushing is optional.