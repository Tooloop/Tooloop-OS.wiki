
--------------------------------------------------------------------------------
**Contents**

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [What packages are installed?](#what-packages-are-installed)
- [Memory and diskspace](#memory-and-diskspace)
- [Assets volume](#assets-volume)
- [Configuration](#configuration)

<!-- /TOC -->

--------------------------------------------------------------------------------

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

| Package                                           | Description                                        |
|:--------------------------------------------------|:---------------------------------------------------|
| x11-xserver-utils                                 | X11 utilities                                      |
| git                                               | Git client                                         |
| unzip                                             | De-archiver for .zip files                         |
| make                                              | Utility for directing compilation                  |
| gcc                                               | GNU C compiler                                     |
| obconf                                            | Openbox configuration GUI                          |
| obmenu                                            | Openbox menu configurator                          |
| [Augeas](http://augeas.net/)                      | Configuration editing tool                         |
| [xombrero](https://github.com/conformal/xombrero) | Minimalist web browser, also used for settings app |


# Memory and diskspace

A naked *Tooloop OS* installation uses less then **80 Mb of RAM** and about **16 GB of
disk space** for the system partitions. The rest is yours.


# Assets volume

You will find a volume mounted at `/assets`. That’s the space to put all your files.
It comes with four folders

    /assets/presentation/    # put your app here
    /assets/data/            # put your images, videos, etc. here
    /assets/screenshots/     # screenshots will be saved here
    /assets/logs/            # log files

The assets folder will be shared in the network.


# Configuration

The plan is to add to implement two config utilities that will enable you to configure *Tooloop Boxes* remotely, using a web interface. [Here is the concept doc for these](settings-server).

For now, please follow these [manual steps to get started](getting-started) and have a look at the [how tos](how-to).
