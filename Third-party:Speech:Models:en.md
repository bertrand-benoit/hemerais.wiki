---
title: Third-party:Speech:Models:en
permalink: /Third-party:Speech:Models:en/
---

espeak+mbrola mode
==================

English male "en1" - Alan V. Black
----------------------------------

*Since Hemera v0.1.*

On RedHat-based distributions, this voice model is not available with
package manager.
To setup it, follow these instructions:

-   download the
    [en1](http://www.tcts.fpms.ac.be/synthesis/mbrola/dba/en1/en1-980910.zip)
    model
-   unzip it, and move the language file to
    [HEMERA_TP_PATH](/Appendix#HEMERA_TP_PATH "wikilink")/speech/data/language


On **Debian-based distributions**, it is available with package
manager:
sudo apt-get install mbrola-en1

After voice model setup, check/update the following [configuration
element](/Appendix#Configuration_file "wikilink")

**`hemera.core.speech.mbrola.language`**`=en1`


[Category:HemeraBook/en](/Category:HemeraBook/en "wikilink")
[Category:admin/en](/Category:admin/en "wikilink")