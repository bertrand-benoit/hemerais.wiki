---
title: Third-party:SpeechRecognition
permalink: /Third-party:SpeechRecognition/
---

|             |
|-------------|
| __TOC__ |

Default (and recommended) mode is **sphinx3**.

requirements
============

Ensure to have installed [SoX v14.2 or
later](/Third-party:Global#SoX_v14.2.2B "wikilink"); then check/update
the following [configuration
elements](/Appendix#Configuration_file "wikilink")

**`hemera.core.speechRecognition.soundRecorder.*`**
**`hemera.core.speechRecognition.soundConverter.*`**

sphinx3 mode
============

*Since Hemera v0.1.*

==cmusphinx3 installation==

### From package

**RedHat-based distributions**
yum install cmusphinx3
Check/update the following [configuration
elements](/Appendix#Configuration_file "wikilink") (See [binary and
library
paths](/Appendix#Binary_and_Library_paths_configuration "wikilink")):

**`hemera.core.speechRecognition.tool.*`**

### From source

To begin, you need to prepare your [computer for compiling source
code](/Third-party:Prepare_to_compile_Source#Needed_packages "wikilink").

**Trick**: you should put source in
***[HEMERA_TP_PATH](/Appendix#HEMERA_TP_PATH "wikilink")/_fromSource***
which has been created to help you keeping track on third-party tools
you have installed for Hemera, and for more ease updating configuration
file (sample gives ready-to-use paths)


**Important**:

-   you MUST checkout sphinxbase, sphinx3 and SphinxTrain into the same
    root directory, such a way, the configuration system will
    automagically find sphinxbase headers and libraries
-   you must get the recommended revision (embedded to following links)

`svn co `[`https://cmusphinx.svn.sourceforge.net/svnroot/cmusphinx/trunk/sphinxbase@10959`](https://cmusphinx.svn.sourceforge.net/svnroot/cmusphinx/trunk/sphinxbase@10959)
`svn co `[`https://cmusphinx.svn.sourceforge.net/svnroot/cmusphinx/trunk/sphinx3@10959`](https://cmusphinx.svn.sourceforge.net/svnroot/cmusphinx/trunk/sphinx3@10959)
`svn co `[`https://cmusphinx.svn.sourceforge.net/svnroot/cmusphinx/trunk/SphinxTrain@10835`](https://cmusphinx.svn.sourceforge.net/svnroot/cmusphinx/trunk/SphinxTrain@10835)

-   sphinxbase compilation instructions:

`cd sphinxbase`
`./autogen.sh`
`make -s`

-   sphinx3 compilation instructions:

` cd ../sphinx3`
` ./autogen.sh`
` make -s`

-   SphinxTrain compilation instructions:

` cd ../SphinxTrain`
` ./configure`
` make -s`

-   check/update [configuration
    file](/Appendix#Configuration_file "wikilink") 1/2 (See [binary and
    library
    paths](/Appendix#Binary_and_Library_paths_configuration "wikilink")):
    -   add following paths, separated by colon, to **hemera.path.bin**
        (or get everything from configuration file sample):
        -   _fromSource/SphinxTrain/bin\*
        -   _fromSource/sphinx3/src/programs
    -   add following paths, separated by colon, to **hemera.path.lib**
        (or get everything from configuration file sample):
        -   _fromSource/sphinxbase/src/libsphinxbase/.libs
        -   _fromSource/sphinxbase/src/libsphinxad/.libs
        -   _fromSource/sphinx3/src/programs/.libs
        -   _fromSource/sphinx3/src/libs3decoder/.libs

<!-- -->

-   check/update [configuration
    file](/Appendix#Configuration_file "wikilink") 2/2:

**`hemera.core.speechRecognition.tool.*`**
**`hemera.core.speechRecognition.soundFeatureCreator.*`**



Models
------

Any models must be encoded in
[UTF-8](/Hemera:Install#UTF-8 "wikilink").
For better efficiencies, you should [create your own
models](/Third-party:SpeechRecognition:Models:create "wikilink").

As quick start, you may install existing models; theoretically you can
use any model compatible with sphinx3.

This is specific instructions for tested models:
[English](/Third-party:SpeechRecognition:Models:en "wikilink"),
[French](/Third-party:SpeechRecognition:Models:fr "wikilink")

[Category:HemeraBook/en](/Category:HemeraBook/en "wikilink")
[Category:admin/en](/Category:admin/en "wikilink")