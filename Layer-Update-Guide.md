### ! This page is still WIP !

**Disclaimer:** Layers are maintained by the developer team. If you still find you need to do a layer update yourself, this is a rough guide to follow.


## Step-by-step guide
1. Update?
1. Perform hidav init to ensure a valid build environment for testing:  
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
Do not run HidaV-Init (again) at this point!  
Doing so would initialize all submodules in the state that was last checked in, thereby rewinding the changes made by the layer update.  
  
1. Foobar


## Common Problems