--------------------------------------------------------------------------------

**Contents**

<!-- MarkdownTOC withLinks:1 -->

- [Default user and password](#default-user-and-password)
- [SSH](#ssh)
- [VNC](#vnc)
- [Aliases](#aliases)
- [Shortcuts](#shortcuts)
- [Poor man’s application watchdog](#poor-man%E2%80%99s-application-watchdog)
- [Set display resolution](#set-display-resolution)

<!-- /MarkdownTOC -->

--------------------------------------------------------------------------------

<a name="default-user-and-password"></a>
# Default user and password

| User    | password |
| :------ | :------- |
| tooloop | tooloop  |

You should probably change that!
Simply type this command in the console

    passwd


<a name="ssh"></a>
# SSH

By default the SSH server is running so you can log into your box remotely from your terminal.

    ssh tooloop@<IP-ADDRESS-OF-YOUR-BOX>

Windows users might want to install [PuTTY](http://www.putty.org/).


<a name="vnc"></a>
# VNC

The VNC server is *not* running by default. You can turn it on, using the alias `tooloop-vnc-on` or in the [Settings Server](https://github.com/vollstock/Tooloop-Settings-Server)


<a name="aliases"></a>
# Aliases

There's a bunch of aliases for your convenience in the terminal. Use them on the local machine or remotely via SSH.

| Shortcut                       | Description                                                                                     |
| :----------------------------- | :------------------------------------------------------------------------------------           |
| `tooloop-presentation-start`   | Calls `/assets/presentation/start-presentation.sh`                                              |
| `tooloop-presentation-stop`    | Calls `/assets/presentation/stop-presentation.sh`                                               |
| `tooloop-presentation-reset`   | Calls stop and start script                                                                     |
| `tooloop-display-off`          | Turns the display off                                                                           |
| `tooloop-display-standby`      | Turns the display to standby                                                                    |
| `tooloop-display-on`           | Turns the display on                                                                            |
| `tooloop-display-blink`        | Makes the desktop background flash. Got more then one box and want to know which one you're on? |
| `tooloop-vnc-on`               | Starts the VNC server                                                                           |
| `tooloop-vnc-off`              | Stops the VNC server                                                                            |
| `tooloop-settings`             | Opens a local browser with the settings UI                                                      |
| `tooloop-screenshot`           | Takes a screenshot immediately, no matter whether the screenshot service is running             |


<a name="shortcuts"></a>
# Shortcuts

| Shortcut           | Description                 |
| :----------------- | :-------------------------- |
| **Helpers**        |                             |
| `Super + t`        | Opens a Terminal            |
| `Super + c`        | Opens a clock               |
| `Super + s`        | Opens the settings          |
| **Windows**        |                             |
| `Super + w`        | Close window                |
| `Super + Esc`      | Send to background          |
| **Screenshots**    |                             |
| `Super + Alt + 3   | Whole display               |


<a name="poor-man%E2%80%99s-application-watchdog"></a>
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


<a name="set-display-resolution"></a>
# Set display resolution

Check available modes

    xrandr

Set a mode

    xrandr --output DisplayPort-0 --mode 1920x1080  --rate 30

If you need to add a mode you know, your hardware is capable of but isn't listed, you can add it manually.
In a terminal generate a modeline

    cvt 3840 2160 30

The output should look something like this

    Modeline "3840x2160_30.00"  338.75  3840 4080 4488 5136  2160 2163 2168 2200 -hsync +vsync

Add the new mode

    sudo xrandr --addmode DisplayPort-0 3840x2160_30.00

And set it the same way as above

    xrandr --output DisplayPort-0 --mode 3840x2160_30.00