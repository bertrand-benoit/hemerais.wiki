---
title: Third-party:Speech:Models:fr
permalink: /Third-party:Speech:Models:fr/
---

espeak+mbrola mode
==================

French Female "fr4" - Babel Technology
--------------------------------------

*Since Hemera v0.1.*

On RedHat-based distributions, this voice model is not available with
package manager.
To setup it, follow these instructions:

-   download the
    [fr4](http://www.tcts.fpms.ac.be/synthesis/mbrola/dba/fr4/fr4-990521.zip)
    model
-   unzip it, and move the language file to
    [HEMERA_TP_PATH](/Appendix#HEMERA_TP_PATH "wikilink")/speech/data/language


On **Debian-based distributions**, it is available with package
manager:
sudo apt-get install mbrola-fr4

After voice model setup, check/update the following [configuration
element](/Appendix#Configuration_file "wikilink")

**`hemera.core.speech.mbrola.language`**`=fr4`


[Category:HemeraBook/en](/Category:HemeraBook/en "wikilink")
[Category:admin/en](/Category:admin/en "wikilink")