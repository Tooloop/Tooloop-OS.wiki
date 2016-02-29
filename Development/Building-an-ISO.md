The Tooloop OS repository is a set of configuration files for [simple-cdd](#),
which is used to create a customized Debian installation ISO. In order to use it,
you need to have a running (Debian?) Linux machine that can run simple-cdd and
therefor build the ISO from the repository.


# Building

Set up a build machine with [Debian Net Installer](https://www.debian.org/distrib/) (I use a virtual machine).  
On the build machine, install simple-cdd  and Git

As root

        apt-get install xorriso simple-cdd git

Clone the repository to somewhere on your hard drive.  
As user

    mkdir ~/tooloop-os
    git clone https://github.com/vollstock/Tooloop-OS.git ~/tooloop-os

Check the fastest Debian mirror (optional).  
As root

    netselect-apt

Whatever the outcome, put that value in `profiles/tooloop.conf`.

Build the ISO

    cd ~/tooloop-os
    build-simple-cdd --profiles tooloop

If everything goes well, after some minutes, you're going to have a ready ISO in `~/tooloop-os/images`.


# Customizing

## Installer

https://wiki.debian.org/Simple-CDD/Howto

## Openbox

http://openbox.org/wiki/Help:Configuration
