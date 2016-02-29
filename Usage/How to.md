# SSH

By default the SSH server is running so you can access your Tooloop Box remotely from the command line:

    ssh tooloop@<IP-OF-YOUR-BOX>

Windows users might want to install [PuTTY](http://www.putty.org/).


# VNC

The VNC server is *not* running by default. You can turn it on, using the alias `tooloop-vnc-on`.


# Aliases

There's a bunch of aliases for your convenience. Use them on the local machine or remotely via SSH.

| Shortcut                     | Description                                     |
|:-----------------------------|:------------------------------------------------|
| `tooloop-presentation-start` | Calls `/home/tooloop/start-presentation.sh`     |
| `tooloop-presentation-stop`  | Calls `/home/tooloop/stop-presentation.sh`      |
| `tooloop-presentation-reset` | Calls stop and start script                     |
| `tooloop-display-off`        | Turns the display off                           |
| `tooloop-display-standby`    | Turns the display to standby                    |
| `tooloop-display-on`         | Turns the display on                            |
| `tooloop-display-blink`      | Makes the desktop background flash              |
| `tooloop-vnc-on`             | Starts the VNC server                           |
| `tooloop-vnc-off`            | Stops the VNC server                            |
| `tooloop-settings`           | *does nothing as there is no settings app, yet* |


# Shortcuts

| Shortcut    | Description        |
|:------------|:-------------------|
| **Helpers** |                    |
| `Super + t` | Opens a Terminal   |
| `Super + c` | Opens a clock      |
| **Windows** |                    |
| `Alt+F4`    | Close window       |
| `Alt+Esc`   | Send to background |

Theres more…
