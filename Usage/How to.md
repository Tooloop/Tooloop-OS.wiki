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


## Processing

Download Processing for Linux 64-bit

    wget –no-check-certificate http://download.processing.org/processing-3.0.2-linux64.tgz

Obviously check the version of the download first. Here’s the [Processing download page](https://processing.org/download/?processing).


## Kivy

Please Follow [the Kivy installation for Debian](https://kivy.org/docs/installation/installation-linux.html#debian-jessie-or-newer).

Run your application, e.g.

    python /assets/presentation/your-application/main.py
