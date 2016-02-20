# Tooloop OS Config Tool

Software/Daemon on each Tooloop Box/OS to configure the player and system.

- Lightweight web server ([Mongoose?](https://github.com/cesanta/mongoose))
- Web interface for direct control of the unit
- Looks like an OSD
- Network API to be controlled by a Tooloop Management Server
- System configuration
  - Change root password
  - Network seetings
  - VNC
  - SSH
  - Media distribution (asset sync, rsync)
  - Avahi
  - Shutdown, reset
  - Choose autostart programs (and open box config)
- Control Plug-ins
  - ATI CCC
  - Nvidia settings
  - Tooloop Player
      - Playback control
      - Playlists
      - Boy groups
      - Log files (proof of play)
      - Configuration



# Tooloop Management Server

Software on a standard, lightweight LAMP server to configure multiple Tooloop Player using its’ network API.

- Webinterface
- Auto discovery of players in the network
- Media distribution to groups of Boxes (rsync? Bittorrent?)
- Playback control of groups (OSC API)
- Configuration single players (see above)
- WoL, shutdown reset