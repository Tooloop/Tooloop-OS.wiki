**Contents**

<!-- MarkdownTOC -->

- [Download Ubuntu](#download-ubuntu)
- [Install the base system](#install-the-base-system)
    - [Language](#language)
    - [Hostname and user](#hostname-and-user)
    - [Partitions](#partitions)
    - [Proxy](#proxy)
    - [Auto updates](#auto-updates)
    - [Software selection](#software-selection)
    - [GRUB](#grub)
    - [Reboot](#reboot)
- [Install Tooloop OS](#install-tooloop-os)

<!-- /MarkdownTOC -->


<a name="download-ubuntu"></a>
# Download Ubuntu

Download the latest [long-term support version of Ubuntu Server](https://www.ubuntu.com/download/server).

Then [make a bootable USB drive](https://help.ubuntu.com/community/Installation/FromUSBStick).

Now boot from your USB drive. You probably will have to set this up in you BIOS.

<a name="install-the-base-system"></a>
# Install the base system

Choose a language for the install process.

[[/images/installation/010-install-language.png]]

Press F4 and select “Install a minimal system” from the Modes menu.  
Then select “Install Ubuntu Server with HWE kernel” from the main menu.

[[/images/installation/020-minimal-system.png]]

<a name="language"></a>
## Language

Choose language timezone, locale keyboard layout to your liking. It won't have any real effect on your system. It’s just the language you will see in the console.

[[/images/installation/030-system-language.png]]  
[[/images/installation/040-location.png]]  
[[/images/installation/050-locale.png]]  
[[/images/installation/060-keyboard.png]]  

<a name="hostname-and-user"></a>
## Hostname and user

Enter a hostname.

[[/images/installation/070-hostname.png]]

Name the default user “tooloop”.

[[/images/installation/080-user.png]]

Don't encrypt the home directory.

[[/images/installation/090-encryption.png]]

<a name="partitions"></a>
## Partitions

Select “manual” paritioning.

[[/images/installation/100-manual-partitioning.png]]

Create partitions in the “Free space” on your harddrive following this scheme:

| #  | Type    | Size   | Bootable | Filesystem | Mounting point | Label  |
| -  | -       | -:     | -        | :-         | :-             | :-     |
| #1 | primary | 8.0 GB | B        | ext4       | /              | System |
| #5 | logical | 8.0 GB |          | swap       | swap           | Swap   |
| #6 | logical | 4.0 GB |          | ext4       | /home          | Home   |
| #7 | logical | * GB   |          | ext4       | /assets        | Assets |

If your wondering about the small size of my assets drive in the screenshot – This is only because of the small virtual harddrive of my VirtualBox. On a real machine, it’s usually the biggest partition. It’s where all your media stuff goes.

Finish partitioning and write changes to disk.

[[/images/installation/110-partitions.png]]

<a name="proxy"></a>
## Proxy

Leave this blank (unless you have an IT guy to tell you otherwise).

[[/images/installation/120-proxy.png]]

<a name="auto-updates"></a>
## Auto updates

We don't want anything that’s not in our control.

[[/images/installation/130-updates.png]]

<a name="software-selection"></a>
## Software selection

Select only “OpenSSH server”.

[[/images/installation/140-software.png]]

This way we can log into our box over SSH right after the first reboot.

<a name="grub"></a>
## GRUB

Yes to GRUB.

[[/images/installation/150-grub.png]]

<a name="reboot"></a>
## Reboot

[[/images/installation/160-reboot.png]]


<a name="install-tooloop-os"></a>
# Install Tooloop OS

After the base system was installed, log into your Tooloop box. You either do it on the machine or via [SSH](how-to#ssh).

Now get the Tooloop OS files and run the installer:

    sudo apt-get install -y git && git clone https://github.com/vollstock/Tooloop-OS.git && sudo Tooloop-OS/install-tooloop-os.sh

After some minutes the system will automatically reboot into you new and shiny Tooloop OS.

If your're curious what the installer does, [it’s here](https://github.com/vollstock/Tooloop-OS/blob/master/install-tooloop-os.sh).

Yay, You're done!  
[Enjoy the first steps on your Tooloop Box](getting-started).

:-)