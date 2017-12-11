# Base system install medium

Download the latest [long-term support version of Ubuntu Server](https://www.ubuntu.com/download/server).

Then [make a bootable USB drive](https://help.ubuntu.com/community/Installation/FromUSBStick.


# Installing the base system


# Clone and install Tooloop OS

After the base system was installed, log into your Tooloob box via [SSH](how-to#ssh).  
You can also use the box itself. Simply right click into the desktop background and open a Terminal from the *Tools* menu.

You will need an internet connection so the installer can be downloaded from guthub.

    git clone https://github.com/vollstock/Tooloop-OS.git && sudo Tooloop-OS/install-tooloop-os.sh``

After downloading the github repository, you will be asked for a password.
The default user is `tooloop` and the default password is `tooloop` as well.

After some minutes the system will automatically reboot into you new and shiny Tooloop OS.

:-)