---
title: Third-party:Speech
permalink: /Third-party:Speech/
---

|             |
|-------------|
| __TOC__ |

Default (and recommended) mode is **espeak+mbrola**.

espeak mode
===========

*Since Hemera v0.1.*
\* Speech synthesizer: [eSpeak](http://espeak.sourceforge.net)
**RedHat-based distributions**
yum install espeak **Debian-based distributions**

`sudo apt-get install espeak`


Check/update the following [configuration
elements](/Appendix#Configuration_file "wikilink")

**`hemera.core.speech.tool.*`**



espeak+mbrola mode
==================

*Since Hemera v0.1.*
To improve quality, it is interesting to use eSpeak as Phoneme mnemonics
writer and [MBROLA Project](http://www.tcts.fpms.ac.be/synthesis/mbrola)
as speech synthesizer.

mbrola binary
-------------

On RedHat-based distributions, mbrola is not available with package
manager.
To get it, follow these instructions:

-   download the
    [binary](http://www.tcts.fpms.ac.be/synthesis/mbrola/bin/pclinux/mbr301h.zip)
-   rename the wanted version to
    [HEMERA_TP_PATH](/Appendix#HEMERA_TP_PATH "wikilink")/speech/bin/mbrola


On Debian-based distributions, mbrola binary and data files are
available with package manager:
sudo apt-get install mbrola
After mbrola setup, check/update the following [configuration
element](/Appendix#Configuration_file "wikilink")

**`hemera.core.speech.mbrola.path`**

espeak and mbrola compatibility
-------------------------------

**Important**: with **espeak v1.44** and newer, you must use the new
option *--pho* to work with **mbrola**; check/update the following
[configuration element](/Appendix#Configuration_file "wikilink")

**`hemera.core.speech.tool.options`**

Models
------

You can use any model compatible with mbrola.

This is specific instructions for tested models:
[English](/Third-party:Speech:Models:en "wikilink"),
[French](/Third-party:Speech:Models:fr "wikilink")

[Category:HemeraBook/en](/Category:HemeraBook/en "wikilink")
[Category:admin/en](/Category:admin/en "wikilink")