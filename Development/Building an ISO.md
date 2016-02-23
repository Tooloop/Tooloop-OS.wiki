# Building an ISO

The Tooloop OS repository is a set of configuration files for [simple-cdd](#),
which is used to create a customized Debian installation ISO. In order to use it,
you need to have a running (Debian?) Linux machine that can run simple-cdd and
therefor build the ISO from the repository.


## Building

1. On the build machine, install simple-cdd  and Git
        apt-get install simple-cdd git
2. Clone the repository to somewhere on your hard drive
        git clone https://github.com/vollstock/Tooloop-OS.git
3. Run the installer
        build-simple-cdd --conf tooloop



## Customizing

- simple-cdd profile
- openbox
