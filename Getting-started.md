HidaV uses OpenEmbedded for building everything. See [[http://www.openembedded.org]] for more information.

# Prerequisites

Although OpenEmbedded builds sandboxes to be reproducible and build host independent you will need some tools to kick-start OpenEmbedded's first stage. After that OE will build an extensive set of tools for compilation and cross-compilation for itself. So **prerequisite #1 is a very very fast machine, preferably with SSDs, and a lot of RAM**. Still, from-scratch builds will take several hours (so try to build incrementally).

Here are the packages you will need for various distributions. These instructions are abbreviated excerpts from [[http://www.openembedded.org/wiki/OEandYourDistro]].

## Ubuntu based systems

`sudo apt-get install sed wget cvs subversion git-core coreutils \
unzip texi2html texinfo libsdl1.2-dev docbook-utils gawk \
python-pysqlite2 diffstat help2man make gcc build-essential \
g++ desktop-file-utils chrpath libgl1-mesa-dev libglu1-mesa-dev \
mercurial autoconf automake groff libtool xterm lzma`

## Fedora based

`sudo yum groupinstall "development tools"

sudo yum install python m4 make wget curl ftp hg tar bzip2 gzip \
unzip python-psyco perl texinfo texi2html diffstat openjade \
docbook-style-dsssl sed docbook-style-xsl docbook-dtds \
docbook-utils sed bc eglibc-devel ccache pcre pcre-devel quilt \
groff linuxdoc-tools patch linuxdoc-tools cmake help2man \
perl-ExtUtils-MakeMaker tcl-devel gettext chrpath ncurses apr \
SDL-devel mesa-libGL-devel mesa-libGLU-devel gnome-doc-utils \
autoconf automake libtool xterm lzma'

## OpenSuSE based

`sudo zypper install python gcc gcc-c++ libtool \
subversion git chrpath automake \
help2man diffstat texinfo mercurial wget lzma`

# Initialize build environment

You only need to do this once for every new from-scratch build.

**get HidaV**

`git clone git://github.com/DFE/HidaV.git`

This will clone the HidaV project into the local sub directory `HidaV/`. Change into this directory by issuing `cd HidaV`.

**run the init script**

Run `./hidav-init.sh` in the repository root. All the git submodules (i.e. the other OE layers we're using plus an up-to-date bitbake) will be initialized and cloned. Upon completion the initialization script will report:

