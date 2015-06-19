This page describes all the steps necessary to set up a HIPOS build environment from scratch. HIPOS uses OpenEmbedded for building everything. Refer to [[http://www.openembedded.org]] for more information.

You need to do this only *once* for every new build environment you're setting up. If you have done this already just continue to [[Building and Debugging]].

# Prerequisites

**A powerful build machine with a lot of RAM, with fast and large HDDs (SSDs preferred)**

Although OpenEmbedded builds sandboxes to be reproducible and build host independent you will need some tools to kick-start OpenEmbedded's first stage. After that OE will build an extensive set of tools for compilation and cross-compilation for itself. No matter what machine you've got, from-scratch builds will tend to take several hours (so try to build incrementally).

For required packages at your build host see [[http://www.openembedded.org/wiki/Getting_started#Required_software]].

# Set up build environment from scratch

You only need to do this once for every new from-scratch build. We've said that already, but we want to be on the safe side.

**Attention** : OpenEmbedded makes heavy use of *absolute pathnames* in all automatically generated scripts. This means that **you cannot move your build environment elsewhere after it has been initialised*. You would have to start from scratch then.

**1. get HIPOS**

`git clone git://github.com/DFE/HIPOS.git`

This will clone the HIPOS project into the local sub directory `HIPOS/`. Change into this directory by issuing 

`cd HIPOS`

optional: Ein bestimmtes Commit auschecken: `git checkout 9bee8a83176d9eb8c67bfb1aa71be6755387f99b` 

**2. run the init script**

Run (exactly like this!):
```
source ./init-open.sh .
```
in the repository root. All the git submodules (i.e. the other OE layers we're using plus an up-to-date bitbake) will be initialized and cloned. The script will also generate bblayers.conf and local.conf from their respective template files.

Continue to [[Building and Debugging &gt;&gt;|Building and Debugging]].