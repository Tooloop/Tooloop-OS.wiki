--------------------------------------------------------------------------------

**Contents**

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [SSH](#ssh)
- [VNC](#vnc)
- [Aliases](#aliases)
- [Shortcuts](#shortcuts)
- [Install apps and frameworks](#install-apps-and-frameworks)
	- [Openframeworks](#openframeworks)
	- [Processing](#processing)
	- [Kivy](#kivy)

<!-- /TOC -->

--------------------------------------------------------------------------------

# SSH

By default the SSH server is running so you can access your Tooloop Box remotely from the command line:

    ssh tooloop@<IP-OF-YOUR-BOX>

Windows users might want to install [PuTTY](http://www.putty.org/).


# VNC

The VNC server is *not* running by default. You can turn it on, using the alias `tooloop-vnc-on`.


# Aliases

There's a bunch of aliases for your convenience. Use them on the local machine or remotely via SSH.

| Shortcut                     | Description                                            |
|:-----------------------------|:-------------------------------------------------------|
| `tooloop-presentation-start` | Calls `/assets/presentation/start-presentation.sh`     |
| `tooloop-presentation-stop`  | Calls `/assets/presentation/stop-presentation.sh`      |
| `tooloop-presentation-reset` | Calls stop and start script                            |
| `tooloop-display-off`        | Turns the display off                                  |
| `tooloop-display-standby`    | Turns the display to standby                           |
| `tooloop-display-on`         | Turns the display on                                   |
| `tooloop-display-blink`      | Makes the desktop background flash                     |
| `tooloop-vnc-on`             | Starts the VNC server                                  |
| `tooloop-vnc-off`            | Stops the VNC server                                   |
| `tooloop-settings`           | *does nothing as there is no settings app, yet*        |
| `tooloop-screenshot`         | Takes a screenshot of the whole display                |
| `tooloop-screenshot-select`  | Takes a screenshot of the selected window or rectangle |

# Shortcuts

| Shortcut         | Description                  |
|:-----------------|:-----------------------------|
| **Helpers**      |                              |
| `Super + t`      | Opens a Terminal             |
| `Super + c`      | Opens a clock                |
| **Windows**      |                              |
| `Super + w`      | Close window                 |
| `Super + Esc`    | Send to background           |
| **Screenshots**  |                              |
| `Super + Alt + 3 | Whole display                |
| `Super + Alt + 4 | Selected window or rectangle |

Theres more…


# Install apps and frameworks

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
