--------------------------------------------------------------------------------

# Contents

<!-- MarkdownTOC -->

- [The desktop](#the-desktop)
- [The assets drive](#the-assets-drive)
- [Install optional stuff](#install-optional-stuff)
    - [Openframeworks](#openframeworks)
    - [Processing](#processing)
    - [Kivy](#kivy)
- [Install your application](#install-your-application)
- [Tooloop Settings Server](#tooloop-settings-server)

<!-- /MarkdownTOC -->

--------------------------------------------------------------------------------

<a name="the-desktop"></a>
# The desktop

Yup, that’s all of it :-)

[[/images/desktop.png]]

There is however one more thing. Move your mouse, trust me, it’s there. A tool called [unclutter](https://sourceforge.net/projects/unclutter/) will hide the cursor while not used.

Now click into the background. This will open the only thing, the desktop has for you, the menu.

[[/images/right-click-menu.png]]

That’s pretty much it. Remember, Tooloop OS is meant to get out of the way of your app.

There’s some [terminal commands](how-to#terminal-commands) and [shortcuts](how-to#shortcuts) if you’re curious.


<a name="the-assets-drive"></a>
# The assets drive

You will find a volume mounted at `/assets`. That’s the space to put all your files.
It contains five folders:

    /assets/presentation/    # put your app here
    /assets/data/            # put your images, videos, etc. here
    /assets/screenshots/     # screenshots will be saved here
    /assets/logs/            # log files, well if your app saves ’em here
    /assets/apps/            # app bundles that are locally available to install through the settings server


<a name="install-optional-stuff"></a>
# Install optional stuff

Tooloop OS ships a script, that helps you install some additional stuff, you might or might not want to have.  
You can launch it either using the right click menu under _tools&rarr;Install stuff_ or by typing in a terminal:

    sudo tooloop-install-optional-stuff

You will be asked for your password.

[[/images/install-stuff.png]]


<a name="openframeworks"></a>
## Openframeworks

You can install openframework using the [optionals installer](#install-optional-stuff).

Copy your app (i.e. the `bin/` folder of your openframeworks project) over to `/assets/presentation/<YOUR_PROJECT>`.

Run your application, e.g.

    /assets/presentation/<YOUR_PROJECT>/<YOUR_APPLICATION>


<a name="processing"></a>
## Processing

You can install Processing using the [optionals installer](#install-optional-stuff).

Run your application, e.g.

    /assets/presentation/processing-x.x.x/processing-java --sketch=/assets/presentation/processing-3.0.2/modes/java/examples/Demos/Graphics/Planets --present

Obviously you'll have to change the processing version in the example.


<a name="kivy"></a>
## Kivy

You can install Processing using the [optionals installer](#install-optional-stuff).

Run your application, e.g.

    python /assets/presentation/kivy-examples/demo/showcase/main.py

or

    python /assets/presentation/<YOUR_PROJECT>/<YOUR_APPLUCATION>.py


<a name="install-your-application"></a>
# Install your application

You application should live in `/assets/presentation/`.  
Copy it there using an SFTP application.

Tooloop OS uses two scripts to start, stop or restart the app.

`/assets/presentation/start-presentation.sh`
`/assets/presentation/stop-presentation.sh`

Whatever command is needed to start or stop your app, put it there.

These scripts are called from

- the desktop menu
- the terminal aliases `tooloop-presentation-start` and `tooloop-presentation-stop`
- the settings server


<a name="tooloop-settings-server"></a>
# Tooloop Settings Server