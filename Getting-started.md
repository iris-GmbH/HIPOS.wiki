HidaV uses OpenEmbedded for building everything. See [[http://www.openembedded.org]] for more information.

# Prerequisites

Although OpenEmbedded builds sandboxes to be reproducible and build host independent you will need some tools to kick-start OpenEmbedded's first stage. After that OE will build an extensive set of tools for compilation and cross-compilation for itself. So **prerequisite #1 is a very very fast machine, preferably with SSDs, and a lot of RAM**. Still, from-scratch builds will take several hours (so try to build incrementally).

Here are the packages you will need for various distributions. These instructions are abbreviated excerpts from [[http://www.openembedded.org/wiki/OEandYourDistro]].

## Ubuntu based systems

{noformat}
sudo apt-get install sed wget cvs subversion git-core coreutils \
unzip texi2html texinfo libsdl1.2-dev docbook-utils gawk \
python-pysqlite2 diffstat help2man make gcc build-essential \
g++ desktop-file-utils chrpath libgl1-mesa-dev libglu1-mesa-dev \
mercurial autoconf automake groff libtool xterm lzma
{noformat}

h3. Fedora based

{noformat}
sudo yum groupinstall "development tools"

sudo yum install python m4 make wget curl ftp hg tar bzip2 gzip \
unzip python-psyco perl texinfo texi2html diffstat openjade \
docbook-style-dsssl sed docbook-style-xsl docbook-dtds \
docbook-utils sed bc eglibc-devel ccache pcre pcre-devel quilt \
groff linuxdoc-tools patch linuxdoc-tools cmake help2man \
perl-ExtUtils-MakeMaker tcl-devel gettext chrpath ncurses apr \
SDL-devel mesa-libGL-devel mesa-libGLU-devel gnome-doc-utils \
autoconf automake libtool xterm
{noformat}

h3. OpenSuSE based

{noformat}
sudo zypper install python gcc gcc-c++ libtool \
subversion git chrpath automake \
help2man diffstat texinfo mercurial wget
{noformat}

h2. Buildumgebung einrichten:

h3. Automatisch (mittels Skript):

Das Init-Skript *hidav-init.sh* ist im *METABUILD* Verzeichnis des *HydraIP* Trees zu finden. Um den kompletten Tree auszuchecken folgendes ausführen:

{noformat}
svn checkout https://dresearchfe.jira.com/svn/HYP/trunk HYP
{noformat}

Daraufhin in das soeben ausgecheckte *HYP* wechseln und das Skript ausführen:

{noformat}
cd HYP
METABUILD/hidav-init.sh
{noformat}

Es wird nun ein Verzeichnis *OE-HidaV* angelegt in das die Build Umgebung heruntergeladen und eingerichtet wird. Wenn das Skript durchgelaufen muss vor jedem Build das in *OE-HidaV* enhaltene *init.sh* aufgerufen werden. Dies setzt alle wichtigen Parameter zum bauen mit bitbake.

h4. Bitbake ausführen

{noformat}
OE-HidaV/init.sh

bitbake <target>
{noformat}

h3. Manuell:

h4. Openembedded und Bitbake

OE Core auschecken:

{noformat}
git clone git://git.openembedded.org/openembedded-core oe
{noformat}

Des weiteren wird *bitbake* benötigt. Die Umgebung erwartet diese im zuvor ausgechecktem Verzeichnis. Eine aktuelle Version kann ebenfalls via git bezogen werden:

{noformat}
oe> git clone git://git.openembedded.org/bitbake
{noformat}

Wie benötigen die Layer:

* meta-openembedded
* meta-texasinstruments
* meta-angstrom

Die benötigten Layer auschecken:

{noformat}
oe> git clone http://cgit.openembedded.org/cgit.cgi/meta-openembedded/
oe> git clone http://git.angstrom-distribution.org/cgi-bin/cgit.cgi/meta-texasinstruments/
oe> git clone http://git.angstrom-distribution.org/cgi-bin/cgit.cgi/meta-angstrom/
{noformat}

h4. Build System initialisieren

Die Buildumgebung wird nun mit dem beigelegtem Init-Skript initialisiert (dies ist auch vor jedem Build via bitbake zu tun):

{noformat}
. ./oe-init-build-env [builddir]
{noformat}

Hier wird nun - falls nicht vorhanden - das Build-Verzeichnis angelegt (*build* als Standard oder <builddir> falls angegeben).

h4. Zusammenfassung

Es liegt nun folgende Struktur vor:

* openembedded-core
** bitbake
** build
*** conf
**** bblayers.conf
**** local.conf
**** ...
*** downloads
*** ...
** oe-init-build-env
** meta\[\]
*** classes
*** conf
*** recipes\[\]
*** ...
** ...

|| build ||
| bblayers.conf | Hier werden die zu verwendenden Layer angegeben |
| local.conf | Konfiguration von Distro, Machine etc. |
| Downloads | Sources landen hier |
|| meta\[...\] ||
| conf | Layer Konfiguration |
| recipes | .bb Rezepte |

h4. Konfiguration

Weitere Layer können einfach geladen und in der *bblayers.conf* hinzugefügt werden. Die Layerpriorität ist unter *meta\[...\]/conf/layer.conf* angegeben.

*bblayers.conf*

{noformat}
# LAYER_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
LCONF_VERSION = "4"

BBFILES ?= ""
BBLAYERS = " \
  --PATH--/oe/meta \
  --PATH--/oe/meta-openembedded/meta-oe \
  --PATH--/oe/meta-texasinstruments \
  --PATH--/oe/meta-angstrom/ \
  "
{noformat}

*local.conf*

Folgende Einträge hinzufügen:

{noformat}
# DEMO Board
MACHINE ??= "c6a816x-evm"
# Productive System
# MACHINE ??= "dm814x-evm"

DISTRO   = "angstrom-2010.x"

{noformat}

h4. Bitbake ausführen

Vor jedem bauen im *oe* Verzeichnis ausführen:

{noformat}
. ./oe-init-build-env [builddir]
{noformat}

Es kann nun wie gehabt gabaut werden:

{noformat}
bitbake <target>
{noformat}