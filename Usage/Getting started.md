--------------------------------------------------------------------------------

**Contents**

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Change default passwords](#change-default-passwords)
- [Configure network](#configure-network)
- [Install graphics drivers](#install-graphics-drivers)
	- [ATI](#ati)
	- [Nvidia](#nvidia)
	- [Intel](#intel)
- [Install frameworks](#install-frameworks)
	- [Openframeworks](#openframeworks)
	- [Processing](#processing)
	- [Kivy](#kivy)
- [Install your application](#install-your-application)

<!-- /TOC -->

--------------------------------------------------------------------------------

Here is the somewhat manual process to get your presentation up and running.

# Change default passwords

The default password for both, the root user and the tooloop user is `tooloop`. Please change that in a production system to something more secure!

Open a Terminal on the Tooloop Box by pressing `Super + t` or login via SSH.

Change the root password

    sudo passwd

Change the password for the tooloop user

    passwd


# Configure network

```
how to setup DHCP
how to get your IP
```

```
how to manual IP
```

# Install graphics drivers

## ATI

Download the driver, and unzip it

Install Kernel headers

    apt-cache search linux-headers-$(uname -r)
    apt-get install linux-headers-$(uname -r)

Run the installer

    ./amd-driver-installer-15.201.2401-x86.x86_64.run

Create initial xorg config using it

    aticonfig --initial

## Nvidia

```
how to Nvidia
```

## Intel

```
how to Intel
```


# Install frameworks


## Openframeworks

Install dependencies

    sudo apt-get install \
    freeglut3 \
    libasound2 \
    libxmu6 \
    libxxf86vm1 \
    g++ \
    libgl1-mesa-glx \
    libglu1-mesa \
    libraw1394-11 \
    libudev1 \
    libdrm2 \
    libglew1.10 \
    libopenal1 \
    libsndfile1 \
    libfreeimage3 \
    libcairo2 \
    libfreetype6 \
    libssl1.0.0 \
    libpulse0 \
    libusb-1.0-0 \
    libgtk-3-0 \
    libopencv-core2.4 \
    libegl1-mesa \
    libgles1-mesa \
    libgles2-mesa \
    libassimp3 \
    librtaudio5 \
    libboost-filesystem1.55.0

Install GStreamer

    sudo apt-get install \
    libgstreamer1.0 \
    libgstreamer-plugins-base1.0 \
    gstreamer1.0-libav \
    gstreamer1.0-pulseaudio \
    gstreamer1.0-x \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-alsa \
    gstreamer1.0-plugins-base \
    gstreamer1.0-plugins-good

Copy your app (i.e. the `bin/` folder of your openframeworks project) over to `/assets/presentation/YOUR_PROJECT`.

Run your application, e.g.

    /assets/presentation/YOUR_PROJECT/your-application


## Processing

Download Processing for Linux 64-bit

    wget -–no-check-certificate http://download.processing.org/processing-3.0.2-linux64.tgz

Obviously check the version of the download first. Here’s the [Processing download page](https://processing.org/download/?processing).

Unpack the downloaded package to the `/assets` drive

    tar xvzf processing-3.0.2-linux64.tgz
    mv processing-3.0.2 /assets/presentation

Run your application, e.g.

    /assets/presentation/processing-3.0.2/processing-java --sketch=/assets/presentation/processing-3.0.2/modes/java/examples/Demos/Graphics/Planets --present


## Kivy

Follow [the Kivy installation for Debian](https://kivy.org/docs/installation/installation-linux.html#debian-jessie-or-newer).

Kivy will install it’s examples to `/usr/share/kivy-examples`.  
If you want those in the `/assets` drive, simply copy them over

    mv /usr/share/kivy-examples /assets/presentation

Run your application, e.g.

    python /assets/presentation/kivy-examples/demo/showcase/main.py



# Install your application

Copy your application to `/assets/presentation/`.

Put startup command in `start-presentation.sh`

Put stop/kill command in `stop-presentation.sh`

Configure it in Openbox config `~/.config/openbox/rc.xml`
