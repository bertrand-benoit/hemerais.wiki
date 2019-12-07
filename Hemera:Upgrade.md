---
title: Hemera:Upgrade
permalink: /Hemera:Upgrade/
---

|             |
|-------------|
| __TOC__ |

Upgrade from release version
============================

Since Hemera v0.2, an automatic updater is provided.
***This page will be updated asap this tool is ready***.


=Upgrade from source code= **Developers** and **contributors** can read
how to [upgrade from source
code](/Hemera:Upgrade_for_developer "wikilink").



After upgrade
=============

Install new third-party tools
-----------------------------

### 0.2

-   [Tomcat](/Third-party:Web "wikilink")

Update your configuration file
------------------------------

There should be soonly a new tool allowing to merge two configuration
files (for instance the new sample version, and your configuration
file).
Until then, you should check new configuration elements from the sample,
and update your configuration file consequently:

`diff "$HOME/.hemera/hemera.conf" config/hemera.conf.sample`

[Category:HemeraBook/en](/Category:HemeraBook/en "wikilink")
[Category:admin/en](/Category:admin/en "wikilink")