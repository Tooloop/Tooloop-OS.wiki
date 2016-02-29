**Contents**
<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [What packages are installed?](#what-packages-are-installed)
- [Assets volume](#assets-volume)
- [Configuration](#configuration)
- [Remote access and monitoring](#remote-access-and-monitoring)

<!-- /TOC -->


# What packages are installed?

These are the packages, that come with a default *Tooloop OS* installation.  
However, it’s a Debian system so if you need additional stuff, it’s probably one `apt-get install` away.


**System features**

| Package                                                             | Description                              |
|:--------------------------------------------------------------------|:-----------------------------------------|
| [Xorg](http://www.x.org/wiki/)                                      | X window system                          |
| [Openbox](http://openbox.org/wiki/Main_Page)                        | lightweight, configurable window manager |
| [Compton](https://github.com/chjj/compton)                          | OpenGL based compositor to enable vsync  |
| OpenSSH                                                             | Remote access (command line)             |
| [x11vnc](http://www.karlrunge.com/x11vnc/)                          | Remote access (visual)                   |
| [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) | Linux sound system                       |
| unclutter                                                           | hides the mouse cursor                   |


**Helper tools**

| Package                      | Description                       |
|:-----------------------------|:----------------------------------|
| x11-xserver-utils            | X11 utilities                     |
| git                          | Git client                        |
| unzip                        | De-archiver for .zip files        |
| make                         | Utility for directing compilation |
| gcc                          | GNU C compiler                    |
| obconf                       | Openbox configuration GUI         |
| obmenu                       | Openbox menu configurator         |
| [Augeas](http://augeas.net/) | Configuration editing tool        |


# Assets volume

- Volume mounted at `/assets`
- Shared in the network


# Configuration

The plan is to add two implement two config utilities that will enable you to configure *Tooloop Boxes* remotely, using a web interface. [Here is the concept doc for these](onfiguration-utilities).

For now, please follow these [manual steps to get started](getting-started).


# Remote access and monitoring

- SSH
- VNC
