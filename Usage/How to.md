--------------------------------------------------------------------------------

**Contents**

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [SSH](#ssh)
- [VNC](#vnc)
- [Aliases](#aliases)
- [Shortcuts](#shortcuts)
- [Poor man’s application watchdog](#poor-mans-application-watchdog)

<!-- /TOC -->

--------------------------------------------------------------------------------

# SSH

By default the SSH server is running on port 10022 for security reasons so you can access your Tooloop Box remotely from the command line:

    ssh tooloop@<IP-OF-YOUR-BOX> -p 10022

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

# Poor man’s application watchdog

Create a script, that will check how many instances of your presentation application are running.  
The following example script will start the presentation if it isn't there. It will also kill one instance of it if there’s more than one running.

E.g. `/assets/scripts/presentation-watchdog.sh`

```
    #!/bin/bash

case $(pidof APPLICATION_NAME | wc -w) in

0)      echo "$(date) - Restarting presentation" >> /assets/logs/presentation.log
        /assets/presentation/start-presentation.sh &
        ;;
1)      # all good
        ;;
*)      echo "$(date) - Too many dicks on the dancefloor, killing presentation" >> /assets/logs/presentation.log
        kill $(pidof APPLICATION_NAME | awk '{print $1}')
        ;;
esac
```

Now you only have to set up a [cron](https://en.wikipedia.org/wiki/Cron) job so the script is automatically called periodically.

Edit your crontab:

    crontab -e

This config will call your script once every minute:

    # min hou dom mon dow   command
      *   *   *   *   *     env DISPLAY=:0.0 sh /assets/scripts/presentation-watchdog.sh

*Hint:* You have to tell cron on which display if should start GUI applications. This is done by adding `env DISPLAY=:0.0` before the actual command.
