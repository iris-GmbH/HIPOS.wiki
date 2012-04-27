## DESIGN DOCUMENT - THIS STUFF IS NOT YET IMPLEMENTED

HidaV's file system employs a layered architecture, combining a readonly root file system (squashfs) with a AUFS overlay to provide for modification so users can change and extend the system, e.g. by installing additional software packages. Multiple mounted AUFS overlays realize snapshot capability. See the AUFS project pages on http://aufs.sourceforge.net/ for more information on AUFS.

Following tools help to easy manage aufs-overlays.

####overlay-list

    overlay-list [-a] [-v] [-h]

Function:<br>
Without parameter, this tool list all used overlays.

Options:<br>
_-a_ list all available overlays<br>
_-v_ verbose outhut<br>
_-h_ print short syntax help<br>

####overlay-add

    overlay-add [-n] <new_overlay_name>

Function:<br>
This tool create a new overlay _\<new_overlay_name\>_ and activate this new overlay. 

Options:<br>
_-n_ do not activate _\<new_overlay_name\>_ (create only)<br>
_-h_ print short syntax help<br>

####overlay-rm

    overlay-rm [-h] [-r | --rollback] <overlay_name>[, <overlay_name> [, <overlay_name> [, ...]]]
    overlay-rm [-h] [-r | --rollback] [-h] <-- | -<num> >

Function:<br>
This tool remove one or more overlays _\<overlay_name\>_. 

Options:<br>
_-r | --rollback_ remove all listed overlays <br>
_--_ remove last r/w overlay<br>
_-\<num\>_ remove last \<num\> overlays<br>
_-h_ print short syntax help<br>

####overlay-stack

    overlay-stack [-c|-f] [-h] <overlay_name1> <overlay_name2> ... <rw_overlay_name> 

Function:<br>
This toll configure an activate a new aufs-stack _\<overlay_name1\>  \<overlay_name1\>  … \<rw_overlay_name\> _ . 

Options:<br>
_-c_ create missing overlays <br>
_-f_ ignore all errors (create new configuration)<br>
_-h_ print short syntax help<br>

####overlay-rollback

    overlay-rollback [-h] <overlay_name>

Function:<br>
This tool rollback and remove last newest overlay _\<overlay_name\>.  

Options:<br>
_-h_ print short syntax help<br>

####overlay-swap

    overlay-swap [-c] [-h] <overlay_name_1> <overlay_name_2>

Function:<br>
This tool is used to exchange 2 overlays _\<overlay_name_1\> and _\<overlay_name_2\>_.
This tool is used to replace a activated overlay with a currently not used overlay. 

Options:<br>
_-c_ create missing overlays <br>
_-h_ print short syntax help<br>

####overlay-reset

    overlay-reset [-h] <rw_overlay_name> 

Function:<br>
This tool is used to delete all existing overlays and create a new overlay _\<rw_overlay_name\>_. 

Options:<br>
_-h_ print short syntax help<br>
