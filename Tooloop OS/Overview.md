# Overview

## What packages are installed?

These are the packages, that come with a default *Tooloop OS* installation.  
However, it’s a Debian system so if you need additional stuff, it’s probably one `apt-get install` away.


**System features**

| Package                                                             | Description                              |
|:--------------------------------------------------------------------|:-----------------------------------------|
| [Xorg](http://www.x.org/wiki/)                                      | X window system                          |
| [Openbox](http://openbox.org/wiki/Main_Page)                        | lightweight, configurable window manager |
| [Compton](https://github.com/chjj/compton)                          | OpenGL based compositor to enable vsync  |
| hsetroot                                                            | set the X background                     |
| OpenSSH                                                             | Remote access (command line)             |
| [x11vnc](http://www.karlrunge.com/x11vnc/)                          | Remote access (visual)                   |
| [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) | Linux sound system                       |
| unclutter                                                           | hides the mouse cursor                   |


**Helper tools**

| Package | Description               |
|:--------|:--------------------------|
| git     | Git client                |
| unzip   |                           |
| make    |                           |
| gcc     | gcc compiler              |
| obconf  | Openbox configuration GUI |
| obmenu  | Openbox menu configurator |


## Shortcuts / aliases

various system aliases


## Remote access and monitoring

- VNC
- SSH


## Assets volume

- Volume mounted at `/assets`
- Shared in the network


## Configuration utilities

The plan is to add two implement two config utilities that will enable you to configure *Tooloop Boxes* remotely, using a web interface. [Here is the concept doc for these](https://github.com/vollstock/Tooloop-OS/wiki/Configuration-utilities).
