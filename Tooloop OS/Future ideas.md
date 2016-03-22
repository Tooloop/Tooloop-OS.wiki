This is a somewhat unorganized list of things to consider when planning ahead.

- Automate the installation of Openframeworks, Kivy and Processing
  - First supply some shell scripts
  - Maybe we can do that in the OS installer, using optional profiles
- Share assets folder in the network (SMB, AFP, FTP)
- Clever mounting of internal and external drive (external SATA or CFAST)
- Watchdog for the application (more the the poor man’s thing in the [How To](how-to))
- Use fail2ban to block brute force attacks on SSH? AT least we don’t use the standard port.
- [Avahi](http://www.avahi.org/)?
- Check whether we can use stuff from [Steam OS](http://steamcommunity.com/groups/steamuniverse/discussions/1/648814395741989999/)
  - Xcompmgr
  - Factory reset from recovery partition
  - Graphics drivers
- Kernal flags? SSD optimization? (check the [PC Engine dudes](https://github.com/ssinyagin/pcengines-apu-debian-cd))
- Asset sync accross groups of Tooloop Boxes ([rsync](https://rsync.samba.org/)? [Sync](https://www.getsync.com)?)
- Nice greeter app as autostart presentation; include a “First steps” dialog so the user is guided through first configuration.
