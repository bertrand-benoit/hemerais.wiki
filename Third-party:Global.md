---
title: Third-party:Global
permalink: /Third-party:Global/
---

|             |
|-------------|
| __TOC__ |

Tools available with package manager
====================================

You must install:
\* (optional - needed to get Hemera source code) Version control system:
[Git](http://git-scm.com/)

-   (optional - needed to get some third-party tools source code)
    Version control system: [Apache
    Subversion](http://subversion.apache.org/)
-   Build tool (Java-based): [Apache Ant](http://ant.apache.org)
-   FileSystem events monitor:
    [inotify-tools](http://inotify-tools.sourceforge.net/)
-   Speech sound player: [SoX](http://sox.sourceforge.net/) (Hemera
    requires **v14.2.0** or later, if your operating system doesn't
    provide it, [install it from
    source](/Third-party:Global#SoX_v14.2.2B "wikilink"))
-   (optional) Fast incremental file transfer tool:
    [rsync](http://rsync.samba.org/)
-   HTML to text converter: [html2text](http://www.mbayer.de/html2text)


**RedHat-based distributions**
yum install ant inotify-tools sox rsync html2text **Debian-based
distributions**
sudo apt-get install ant inotify-tools sox rsync html2text
Check/update the following [configuration
elements](/Appendix#Configuration_file "wikilink") (See [binary and
library
paths](/Appendix#Binary_and_Library_paths_configuration "wikilink"))

**`hemera.core.iomanager.inputMonitor.*`**
**`hemera.core.iomanager.ioProcessorMonitor.*`**
**`hemera.core.speech.soundPlayer.*`**
**`hemera.core.speechRecognition.soundRecorder.*`**
**`hemera.core.command.general.*`**


To complete [Apache Ant](http://ant.apache.org) installation, you must:

-   ensure ANT_HOME environment variable is [set on your
    system](http://ant.apache.org/manual/install.html#setup)
-   **OR** define the [configuration
    element](/Appendix#Configuration_file "wikilink")
    **environment.ant.home**



Other tools
===========

Java
----

You need a Java 6 version or later.
You can use [OpenJDK version](http://openjdk.java.net/), or
[Oracle/Sun](http://www.oracle.com/technetwork/java/index.html) one.
**Standard users** can use a Java Runtime Environment (JRE);
**developers**, **contributors** (and optionally **advanced users**)
must use a Java Development Kit (JDK).

After the installation of the version of your choice, you must:

-   ensure JAVA_HOME environment variable is set on your system
-   **OR** define the [configuration
    element](/Appendix#Configuration_file "wikilink")
    **environment.java.home**


===OpenJDK version=== [OpenJDK](http://openjdk.java.net/) is now
available in lots of distribution package manager.
For **Standard users**:
**RedHat-based distributions**
yum install java-1.6.0-openjdk **Debian-based distributions**
sudo apt-get install openjdk-6-jre
For **developers** and **contributors**:
**RedHat-based distributions**
yum install java-1.6.0-openjdk-devel **Debian-based distributions**
sudo apt-get install openjdk-6-jdk


===Oracle/Sun version=== Download the version matching your Operating
System and architecture, from the
[Oracle/Sun](http://www.oracle.com/technetwork/java/index.html).



GNU which
---------

On Debian-based distributions, *GNU which* is not available by
default.
You must install it from source, following these instructions:

-   prepare your machine to [compile
    source](/Third-party:Prepare_to_compile_Source#Needed_packages "wikilink")
-   download [v2.20](http://ftp.gnu.org/gnu/which/) of [GNU Which
    source](http://www.gnu.org/software/which/)
-   compile and install:

`./configure`
`make -s`
`sudo make install`

GNU version of *which* will now be available in **PATH**.



SoX v14.2+
----------

If your operating system doesn't provide SoX v14.2.0 or later, you must
install it from source, following these instructions:

-   prepare your machine to [compile
    source](/Third-party:Prepare_to_compile_Source#Needed_packages "wikilink")
-   download
    [v14.3.2](https://sourceforge.net/projects/sox/files/sox/14.3.2/) or
    later
-   uncompress it in
    ***[HEMERA_TP_PATH](/Appendix#HEMERA_TP_PATH "wikilink")/_fromSource***
    which has been created to help you keeping track on third-party
    tools you have installed for Hemera, and for more ease updating
    [configuration file](/Appendix#Configuration_file "wikilink")
    (sample gives ready-to-use paths)
-   rename the directory from *sox-14.3.2* (or anything else) to *sox*,
    such a way you can use directly the [binary and library
    paths](/Appendix#Binary_and_Library_paths_configuration "wikilink")
    configuration provided by the sample
-   configure

`./configure`

-   ensure end of report indicates support to your Sound Device (usually
    [ALSA project](http://www.alsa-project.org/) or [Pulse
    Audio](http://www.pulseaudio.org/)). If it is NOT the case, ensure
    you have correctly prepared your machine to [compile
    source](/Third-party:Prepare_to_compile_Source#Needed_packages "wikilink").
    This is a report part sample:

` OPTIONAL DEVICE DRIVERS`
` alsa (Linux)...............yes`
` pulseaudio.................yes`

-   compile:

`make -s`

-   check/update your [configuration
    file](/Appendix#Configuration_file "wikilink") 1/2 (See [binary and
    library
    paths](/Appendix#Binary_and_Library_paths_configuration "wikilink")):
    -   add following paths, separated by colon, to **hemera.path.bin**
        (or get everything from configuration file sample):
        -   _fromSource/sox/src
    -   add following paths, separated by colon, to **hemera.path.lib**
        (or get everything from configuration file sample):
        -   _fromSource/sox/src/.libs

<!-- -->

-   check/update your [configuration
    file](/Appendix#Configuration_file "wikilink") 2/2:

**`hemera.core.speech.soundPlayer.*`**
**`hemera.core.speechRecognition.soundRecorder.*`**

[Category:HemeraBook/en](/Category:HemeraBook/en "wikilink")
[Category:admin/en](/Category:admin/en "wikilink")