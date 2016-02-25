This guide describes step by step what the automatic installer does for you.  
If you want to fiddle with the setup or simply are curious about what happens under the hood, this is a good starting point.  
After doing all these steps in sequence, you will end up with the same system as if installed from an ISO.

**Contents**
<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Debian installer](#debian-installer)
- [Post install](#post-install)
	- [Enable non-free and contrib packages**](#enable-non-free-and-contrib-packages)
	- [Silent boot](#silent-boot)
	- [Auto login](#auto-login)
	- [Make the assets partition readable for the tooloop user](#make-the-assets-partition-readable-for-the-tooloop-user)
	- [Install additional Packages](#install-additional-packages)
	- [Openbox and session](#openbox-and-session)
	- [Allow shutdown commands for everyone](#allow-shutdown-commands-for-everyone)
	- [Disable screen saver](#disable-screen-saver)
	- [Graphics driver](#graphics-driver)
		- [AMD Radeon](#amd-radeon)
		- [Nvidia](#nvidia)
- [Merge this in](#merge-this-in)

<!-- /TOC -->


# Debian installer

Download and use [Debian Jessie netinst for amd64](https://www.debian.org/distrib/netinst).

When asked, set up 4 partitions:

    #1  primary  10.0 GB  ext4  /
    #5  logical   8.0 GB  swap  swap
    #6  logical  20.0 GB  ext4  /home
    #6  logical  76.0 GB  ext4  /assets

In *Software selection* (tasksel) deselect everything.


# Post install


## Enable non-free and contrib packages**

In `/etc/apt/sources.list` add to each line

    <... jessie main> contrib non-free

Also add backports

    # jessie backports
    deb http://ftp.de.debian.org/debian/ jessie-backports main contrib non-free
    deb-src http://ftp.de.debian.org/debian/ jessie-backports main contrib non-free

Update the apt cache

    apt update


## Silent boot

Change the GRUB config file `/etc/default/grub`

    GRUB_DEFAULT=0
    GRUB_TIMEOUT=0
    GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
    GRUB_CMDLINE_LINUX_DEFAULT="quiet"
    GRUB_CMDLINE_LINUX="console=tty12"

Afterwards call:

    update-grub2

This will make sure, that the GRUB menu never shows. Also all GRUB messages are printed to tty12, so we don't get to see them in tty1.


## Auto login

    mkdir /etc/systemd/system/getty\@tty1.service.d
    nano /etc/systemd/system/getty\@tty1.service.d/autologin.conf

Content:

    [Service]
    ExecStart=
    ExecStart=/sbin/agetty --autologin "tooloop" %I


## Make the assets partition readable for the tooloop user

    chown tooloop:tooloop /assets/


## Install additional Packages

    apt-get update && apt-get install --no-install-recommends ssh sudo xorg x11-xserver-utils openbox obmenu obconf compton hsetroot x11vnc pulseaudio unclutter git unzip make gcc


## Openbox and session

Copy these files

| Description        | File / folder             | Location                    |
|:-------------------|:--------------------------|:----------------------------|
| Openbox config     | files/Openbox config/     | ~/.config/openbox/rc.xml    |
| Right-click menu   | files/Openbox config/     | ~/.config/openbox/menu.xml  |
| Autostart          | files/Openbox config/     | ~/.config/openbox/autostart |
| Theme              | files/Openbox theme/      | /usr/share/themes/Tooloop/  |
| Icons              | files/Menu icons/         | ~/.config/icons/*           |
| Environment config | files/Environment config/ | ~/.profile                  |
| Bash config        | files/Environment config/ | ~/.bashrc                   |

For easy customization of Openbox stuff use the GUI tools: `obconf` and `obmenu`.

**TODO** check proper way for aliases so they are available for
* tooloop user local
* tooloop user via ssh
* su


## Allow shutdown commands for everyone

Edit the file `/etc/sudoers` to allow the normal user to shutdown and restart.

    nano /etc/sudoers

Add this line to the very end of the file so it doesn't get overwritten by other rules

    tooloop     ALL=(ALL) NOPASSWD: /sbin/poweroff, /sbin/reboot, /sbin/shutdown

Now you can simply add execute commands to the menu calling one of these calls

    sudo shutdown -h now
    sudo shutdown -r now

    # or

    sudo poweroff
    sudo reboot


## Disable screen saver

Put this in ~/.config/openbox/autostart

    # turn screen saver off
    xset s 0
    xset s blank
    xset s off

    # disable DPMS (Energy Star) features
    xset dpms 0 0 0
    xset -dpms

    # disable bell
    xset b off

We can always turn the screen on and with these commands:

    xset dpms force off
    xset dpms force standby
    xset dpms force on && xset -dpms
    # xset dpms force on will implicitly enable DPMS features, we hence turn it back off at the same time


## Graphics driver

### AMD Radeon

Download the driver, and unzip it

Install Kernel headers

    apt-cache search linux-headers-$(uname -r)
    apt-get install linux-headers-$(uname -r)

Run the installer

    ./amd-driver-installer-15.201.2401-x86.x86_64.run

Create initial xorg config using it

    aticonfig --initial


### Nvidia



---------------------------------------------------------------------


# Merge this in

**Compton**

Start it with these options in the Openbox autostart file to have vsync enabled (also for fullscreen video)

    compton --backend glx --vsync opengl-swc --refresh-rate 60 --glx-no-stencil
--glx-no-rebind-pixmap &

(i) Compton can do a benchmark to check performance influence of each parameter.

GLX backend is needed for the used vsync option. The last parameters (`--refresh-rate 60 --glx-no-stencil --glx-no-rebind-pixmap`), however work but are to be examined in terms of performance.

**Desktop background**

Add this line to to the Openbox autostart file

    # set black background
    hsetroot -solid '#000000' &

**x11vnc**

Follow [this guide](https://www.debian-administration.org/article/135/Remotely_administering_machines_graphically_with_VNC) for configuration and put it in the Openbox autostart file

    # start VNC server
    x11vnc -shared -forever &



**Auto start Openbox**

Edit or create a `.bash_profile`

    nano .bash_profile

Add this line

    # make every GUI tool appear on display 0, even from SSH export DISPLAY=:0

    #[[ $fgconsole 2>/dev/null) == 1 ]] && exec startx -- vtl &> /dev/null
    startx
