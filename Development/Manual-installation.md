This guide describes step by step what the automatic installer does for you.  
If you want to fiddle with the setup or simply are curious about what happens under the hood, this is a good starting point.  
After doing all these steps in sequence, you will end up with the same system as if installed from an ISO.

--------------------------------------------------------------------------------

**Contents**

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Debian installer](#debian-installer)
- [Install additional Packages](#install-additional-packages)
- [Post install](#post-install)
	- [Add tooloop to sudo group](#add-tooloop-to-sudo-group)
	- [Allow shutdown commands without a password](#allow-shutdown-commands-without-a-password)
	- [Auto login](#auto-login)
	- [Make the /assets partition readable for the tooloop user](#make-the-assets-partition-readable-for-the-tooloop-user)
	- [Silent boot](#silent-boot)
	- [Change SSH port for security](#change-ssh-port-for-security)
	- [Enable non-free and contrib packages](#enable-non-free-and-contrib-packages)
	- [Openbox and session configuration](#openbox-and-session-configuration)
- [To Do](#to-do)
	- [Graphics driver](#graphics-driver)
		- [AMD Radeon](#amd-radeon)
		- [Nvidia](#nvidia)
		- [Intel](#intel)
	- [Compton](#compton)
	- [x11vnc](#x11vnc)

<!-- /TOC -->

--------------------------------------------------------------------------------

# Debian installer

Download and use [Debian Jessie netinst for amd64](https://www.debian.org/distrib/netinst).

When asked, set up 4 partitions:

    #1  primary  4.0 GB  ext4  /
    #5  logical  8.0 GB  swap  swap
    #6  logical  4.0 GB  ext4  /home
    #6  logical    * GB  ext4  /assets

In *Software selection* (tasksel) deselect everything.


# Install additional Packages

apt-get update && apt-get install --no-install-recommends ssh sudo xorg x11-xserver-utils openbox obmenu obconf compton x11vnc pulseaudio unclutter scrot git sudo unzip make gcc augeas-doc augeas-lenses augeas-tools



# Post install

Do everything as root

    su

## Add tooloop to sudo group

    adduser tooloop sudo

## Allow shutdown commands without a password

```
cat /etc/sudoers.d/tooloop-shutdown <<EOF
tooloop     ALL=(ALL) NOPASSWD: /sbin/poweroff, /sbin/reboot, /sbin/shutdown
EOF
```

Now you can simply add execute commands to the menu calling one of these calls

    sudo shutdown -h now
    sudo shutdown -r now

    # or

    sudo poweroff
    sudo reboot

## Auto login

```
mkdir /etc/systemd/system/getty\@tty1.service.d
cat /etc/systemd/system/getty\@tty1.service.d/autologin.conf <<'EOF'
[Service]
ExecStart=
ExecStart=/sbin/agetty --skip-login --noissue --autologin "tooloop" %I
EOF
```

## Make the /assets partition readable for the tooloop user

    chown tooloop:tooloop /assets/

## Silent boot

```
augtool<<EOF
set /files/ets/default/grub/GRUB_DEFAULT 0
set /files/ets/default/grub/GRUB_TIMEOUT 0
set /files/ets/default/grub/GRUB_DISTRIBUTOR "lsb_release -i -s 2> /dev/null || echo Debian"
set /files/ets/default/grub/GRUB_CMDLINE_LINUX "console=tty12"
set /files/ets/default/grub/GRUB_CMDLINE_LINUX_DEFAULT "quiet loglevel=3 vga=current"
save
EOF
```
Update GRUB2

    update-grub2

Clear the Debian warranty message

    rm /etc/motd

Get rid of the last login message

    touch /home/tooloop/.hushlogin

## Change SSH port for security

```
augtool<<EOF
set /files/etc/ssh/sshd_config/Port 10022
save
EOF
```


## Enable non-free and contrib packages

```
augtool<<EOF
setm /files/etc/apt/sources.list/*/ component "main contrib non-free"
EOF
```

## Openbox and session configuration

Get the config files from GitHub

    git clone https://github.com/vollstock/Tooloop-OS.git

Copy these files

| File / folder               | Location                      |
|:----------------------------|:------------------------------|
| files/bash-config/bashrc    | /home/tooloop/.bashrc         |
| files/openbox-theme/*       | /usr/share/themes             |
| files/openbox-config/*      | /home/tooloop/.config/openbox |
| files/openbox-menu-icons/*  | /home/tooloop/.config/icons/* |
| files/start-presentation.sh | /assets/presentation/         |
| files/stop-presentation.sh  | /assets/presentation/         |


Chown everything in /home/tooloop to the tooloop user

		chown -R tooloop:tooloop /home/tooloop



---------------------------------------------------------------------


# To Do


## Compton

Start it with these options in the Openbox autostart file to have vsync enabled (also for fullscreen video)

    compton --backend glx --vsync opengl-swc --refresh-rate 60 --glx-no-stencil
--glx-no-rebind-pixmap &

(i) Compton can do a benchmark to check performance influence of each parameter.

GLX backend is needed for the used vsync option. The last parameters (`--refresh-rate 60 --glx-no-stencil --glx-no-rebind-pixmap`), however work but are to be examined in terms of performance.


## x11vnc

Follow [this guide](https://www.debian-administration.org/article/135/Remotely_administering_machines_graphically_with_VNC) for configuration and put it in the Openbox autostart file

    # start VNC server
    x11vnc -shared -forever &
