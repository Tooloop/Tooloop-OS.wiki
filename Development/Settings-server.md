*– This is a conecept document, nothing here is implemented –*

# Tooloop OS Config Tool

Software/Daemon on each Tooloop Box/OS to configure the player and system.

![](https://github.com/vollstock/Tooloop-OS/wiki/images/concept_settings_system.png)

![](https://github.com/vollstock/Tooloop-OS/wiki/images/concept_settings_network.png)

**Features**

- Web interface for control of the unit through a browser over the network ([Mongoose?](https://github.com/cesanta/mongoose))
- Simple [wrapper app](https://wiki.gnome.org/Projects/WebKitGtk/ProgrammingGuide/Tutorial) so we can use that same website as a local settings app
- Network API to be controlled by a Tooloop Management Server
- Configuration options
  - Change root password
  - Network settings
  - VNC (on/off, password)
  - SSH (on/off)
  - Media distribution (asset sync, rsync)
  - Zero-configuration networking (Avahi)
  - Shutdown, reset
  - Choose autostart programs (and open box config for it)
- Control Plug-ins (?)
  - ATI CCC
  - Nvidia settings
  - Your custom application, e.g.
    - Playback control
    - Log files
    - Configuration



# Tooloop Management Server

Software on a standard, lightweight LAMP server to configure multiple Tooloop Player using its network API.

- Web interface
- Auto discovery of players in the network
- Media distribution to groups of Boxes (rsync? Bittorrent?)
- Playback control of groups (OSC API)
- Configuration single players (see above)
- WoL, shutdown, reset
