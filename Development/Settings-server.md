*– This is a conecept document, not much is implemented –*

# Tooloop OS settings server

Software/Daemon on each Tooloop Box to configure the system.

**Features**

- Web interface to control/configure the unit using a browser either locally or from remote ([Mongoose?](https://github.com/cesanta/mongoose))
- REST API to be controlled by a [Tooloop Management Server](#tooloop-management-server)
- Control Plug-in for custom application, e.g.
  - Playback control
  - Configuration

## UI

![](https://github.com/vollstock/Tooloop-OS/wiki/images/concept_settings_dashboard.png)

![](https://github.com/vollstock/Tooloop-OS/wiki/images/concept_settings_presentation.png)

![](https://github.com/vollstock/Tooloop-OS/wiki/images/concept_settings_network.png)

![](https://github.com/vollstock/Tooloop-OS/wiki/images/concept_settings_services.png)

![](https://github.com/vollstock/Tooloop-OS/wiki/images/concept_settings_system.png)



# Tooloop Management Server

Software on a standard, lightweight LAMP server to configure multiple Tooloop Player using its network API.

- Web interface
- Auto discovery of players in the network
- Media distribution to groups of Boxes (rsync? Bittorrent?)
- Playback control of groups (OSC API)
- Configuration single players (see above)
- WoL, shutdown, reset
