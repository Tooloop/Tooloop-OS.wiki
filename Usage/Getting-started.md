--------------------------------------------------------------------------------

# Contents

<!-- MarkdownTOC -->

- [The desktop](#the-desktop)
- [Tooloop Settings Server](#tooloop-settings-server)
- [Install optional stuff](#install-optional-stuff)
- [Copying files](#copying-files)
- [Develop your own app](#develop-your-own-app)
    - [Openframeworks](#openframeworks)
    - [Processing](#processing)
    - [Kivy](#kivy)

<!-- /MarkdownTOC -->

--------------------------------------------------------------------------------

<a name="the-desktop"></a>
# The desktop

The screenshot shows the Tooloop OS desktop in all it’s glory. Yup, that’s all of it :-)  
By the way, this is also a screenshot of the boot process.

[[/images/desktop.png]]

There is however one more thing. Move your mouse, trust me, it’s there. A tool called [unclutter](https://sourceforge.net/projects/unclutter/) hides the cursor while not used.

Now click into the background. This will open the only thing, the desktop has for you, the menu.

[[/images/right-click-menu.png]]

That’s pretty much it. Remember, *Tooloop OS* is meant to get out of the way.

There’s some [terminal commands](how-to#terminal-commands) and [shortcuts](how-to#shortcuts) if you’re curious.

<a name="tooloop-settings-server"></a>
# Tooloop Settings Server

It’s the settings app of Tooloop OS and as such can be used to easily manage and configure your machine.

[[/images/settings-server.png]]

It’s called a server, because it’s a also web application. You can open it in a browser on any machine in the network. It also has an extensive REST API so it can be integrated in other tools (think managing many boxes) in the future.

You can open it

- from the desktop menu
- with the terminal aliases `tooloop-settings`
- by typing the IP address of your box in a browser on another machine

It’s still lacking documentation but it provides some cool features and it also has a plugin interface so you can add controls for you own app right into the settings server.

Have a look at its’ [GitHub repo](https://github.com/vollstock/Tooloop-Settings-Server).


<a name="install-optional-stuff"></a>
# Install optional stuff

Tooloop OS ships a script, that helps you install some additional stuff, you might or might not want to have.  
You can launch it either using the right click menu under _tools&rarr;Install stuff_ or by typing in a terminal:

    sudo tooloop-install-optional-stuff

You will be asked for your password.

[[/images/install-stuff.png]]


<a name="copying-files"></a>
# Copying files

The easiest way to copy files on the machine is using an SFTP browser like [FileZilla](https://filezilla-project.org/) or [Cyberduck](https://cyberduck.io/).

You will find a volume mounted at `/assets`. That’s the space to put all your files.
It contains five folders:

    /assets/presentation/    # put your app here
    /assets/data/            # put your images, videos, etc. here
    /assets/screenshots/     # screenshots will be saved here
    /assets/logs/            # log files, well if your app saves ’em here
    /assets/apps/            # app bundles that are locally available to install through the settings server


<a name="develop-your-own-app"></a>
# Develop your own app

You want to develop an app of yourself – cool, that’s what *Tooloop* is for :-)  
Simply follow some conventions and it will behave as a first class citizen on *Tooloop OS*.

You application should live in `/assets/presentation/`.

Tooloop OS uses two scripts to start, stop or restart the app.

`/assets/presentation/start-presentation.sh`  
`/assets/presentation/stop-presentation.sh`

Whatever command is needed to start or stop your app, put it in there.

These scripts are called from

- the desktop menu
- the terminal aliases `tooloop-presentation-start` and `tooloop-presentation-stop`
- the settings server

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