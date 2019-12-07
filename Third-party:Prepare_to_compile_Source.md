---
title: Third-party:Prepare to compile Source
permalink: /Third-party:Prepare_to_compile_Source/
---

Why compiling source code ?
===========================

According to your Operating System distribution/version, and your Hemera
use, you may need compiling source code of some third-party tools.
For instance, it is the case if you want to install
[cmusphinx3](/Third-party:SpeechRecognition#From_source "wikilink") from
source code, or for Debian-like distribution to install [GNU version of
which](http://www.gnu.org/software/which/).
==Needed packages== This is the needed packages:
**RedHat-based distributions**
yum install patch libtool automake libsndfile libsndfile-devel bison gcc
gcc-c++ make csh gawk gzip glibc-devel tcl-devel alsa-lib-devel
pulseaudio-libs-devel **Debian-based distributions**
sudo apt-get install patch libtool automake libsndfile1 libsndfile1-dev
bison gcc g++ make csh gawk gzip libglib2.0-dev tcl-dev libasound2-dev
libpulse-dev

Additional packages for compiling i686 version on x86_64 Operating System
--------------------------------------------------------------------------

If you want to compile source code for i686 architecture, or if it is
recommended to do so (it will be mention); this is the needed
packages:
N.B.: on older GNU/Linux version, you must use i386 or i586 instead of
i686

**RedHat-based distributions**
yum install glibc-devel.i686 libsndfile.i686 libsndfile-devel.i686
**Debian-based distributions**
sudo apt-get install lib32gcc1 libc6-dev-i386 gcc-multilib

[Category:HemeraBook/en](/Category:HemeraBook/en "wikilink")
[Category:admin/en](/Category:admin/en "wikilink")
[Category:Developer/en](/Category:Developer/en "wikilink")