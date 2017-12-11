--------------------------------------------------------------------------------

**Contents**

<!-- MarkdownTOC -->

- [The desktop](#the-desktop)
- [The assets drive](#the-assets-drive)
- [Optional stuff](#optional-stuff)
    - [ATI](#ati)
    - [Nvidia](#nvidia)
    - [Intel](#intel)
- [Install frameworks](#install-frameworks)
    - [Openframeworks](#openframeworks)
    - [Processing](#processing)
    - [Kivy](#kivy)
- [Install your application](#install-your-application)
- [Assets volume](#assets-volume)
- [Tooloop Settings Server](#tooloop-settings-server)

<!-- /MarkdownTOC -->

--------------------------------------------------------------------------------

<a name="the-desktop"></a>
# The desktop

<a name="the-assets-drive"></a>
# The assets drive

<a name="optional-stuff"></a>
# Optional stuff

<a name="ati"></a>
## ATI

Download the driver, and unzip it

Install Kernel headers

    apt-cache search linux-headers-$(uname -r)
    apt-get install linux-headers-$(uname -r)

Run the installer

    ./amd-driver-installer-15.201.2401-x86.x86_64.run

Create initial xorg config using it

    aticonfig --initial

<a name="nvidia"></a>
## Nvidia

```
how to Nvidia
```

<a name="intel"></a>
## Intel

```
how to Intel
```


<a name="install-frameworks"></a>
# Install frameworks


<a name="openframeworks"></a>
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

Install GStreamer (Debian)

    sudo apt-get install \
    libgstreamer1.0 \
    libgstreamer-plugins-base1.0 \
    gstreamer1.0 \
    gstreamer1.0-libav \
    gstreamer1.0-pulseaudio \
    gstreamer1.0-x \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-alsa \
    gstreamer1.0-plugins-base \
    gstreamer1.0-plugins-good \
    gstreamer1.0-rtsp

Install Gstreamer (Ubuntu))

    sudo apt-get install \
    libgstreamer1.0-0 \
    libgstreamer-plugins-base1.0-0 \
    gstreamer1.0 \
    gstreamer1.0-libav \
    gstreamer1.0-pulseaudio \
    gstreamer1.0-x \
    gstreamer1.0-plugins-base \
    gstreamer1.0-plugins-good \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly \
    gstreamer1.0-alsa \
    libgstrtspserver-1.0-0


Copy your app (i.e. the `bin/` folder of your openframeworks project) over to `/assets/presentation/YOUR_PROJECT`.

Run your application, e.g.

    /assets/presentation/YOUR_PROJECT/your-application


<a name="processing"></a>
## Processing

Download Processing for Linux 64-bit

    wget -–no-check-certificate http://download.processing.org/processing-3.0.2-linux64.tgz

Obviously check the version of the download first. Here’s the [Processing download page](https://processing.org/download/?processing).

Unpack the downloaded package to the `/assets` drive

    tar xvzf processing-3.0.2-linux64.tgz
    mv processing-3.0.2 /assets/presentation

Run your application, e.g.

    /assets/presentation/processing-3.0.2/processing-java --sketch=/assets/presentation/processing-3.0.2/modes/java/examples/Demos/Graphics/Planets --present


<a name="kivy"></a>
## Kivy

Follow [the Kivy installation for Debian](https://kivy.org/docs/installation/installation-linux.html#debian-jessie-or-newer).

Kivy will install it’s examples to `/usr/share/kivy-examples`.  
If you want those in the `/assets` drive, simply copy them over

    mv /usr/share/kivy-examples /assets/presentation

Run your application, e.g.

    python /assets/presentation/kivy-examples/demo/showcase/main.py



<a name="install-your-application"></a>
# Install your application

Copy your application to `/assets/presentation/`.

Put startup command in `start-presentation.sh`

Put stop/kill command in `stop-presentation.sh`

Configure it in Openbox config `~/.config/openbox/rc.xml`


<a name="assets-volume"></a>
# Assets volume

You will find a volume mounted at `/assets`. That’s the space to put all your files.
It comes with four folders

    /assets/presentation/    # put your app here
    /assets/data/            # put your images, videos, etc. here
    /assets/screenshots/     # screenshots will be saved here
    /assets/logs/            # log files
    /assets/apps/            # app bundles that are locally available to install


<a name="tooloop-settings-server"></a>
# Tooloop Settings Server