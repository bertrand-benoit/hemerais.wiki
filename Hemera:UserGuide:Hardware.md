---
title: Hemera:UserGuide:Hardware
permalink: /Hemera:UserGuide:Hardware/
---

Before using Hemera, you must ensure hardware is well configured.

Microphone
==========

You must ensure you can record with your microphone.

If you are using directly [ALSA project](http://www.alsa-project.org/),
you may find interesting information:

-   on [unofficial wiki](http://alsa.opensrc.org/)
-   on [The Linux Documentation
    Project](http://tldp.org/HOWTO/Alsa-sound-6.html)


If you are using [Pulse Audio](http://www.pulseaudio.org/), you may find
interesting information:

-   for RedHat-based distributions, on [Fedora
    Wiki](http://doc.fedora-fr.org/wiki/PulseAudio)
-   for Debian-based distributions, on [Ubuntu
    Documentation](http://doc.ubuntu-fr.org/pulseaudio)

You may need to use
[pavucontrol](http://0pointer.de/lennart/projects/pavucontrol/) to
ensure:

-   output AND input are defined
-   the good input is the default one (in case you have several)
-   the good input is NOT in 'mute'
-   [sox/rec](http://sox.sourceforge.net/) (which is used by Hemera)
    uses the good input (it must NOT use "monitor")


**In any case**, you may test your microphone with a recording tool like
[Audacity](http://audacity.sourceforge.net/).

You can then use the
[soundChecker](/Hemera:QuickStart#Quick_sound_check "wikilink") provided
with Hemera to ensure your configuration is good.

Camera/Webcam
=============

(will come later)


Back to [User Guide](/Hemera:UserGuide "wikilink")

[Category:HemeraBook/en](/Category:HemeraBook/en "wikilink")
[Category:user/en](/Category:user/en "wikilink")