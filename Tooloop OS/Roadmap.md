# 0.9

Make the system ready and reach out to friends and communities to get feedback.

- Finish first design draft and document it
- Provide easy ways to do basic configuration (aliases, tools, how-to docs)
- Provide easy ways to install optional stuff (frameworks, drivers, etc.)
- First version of the [Settings server](https://github.com/vollstock/Tooloop-Settings-Server)


# 1.0

First release.  
Implementing things learned from feedback.

- Get Graphics card installation right (maybe include drivers)


# Future ideas

This is a somewhat unorganized list of things to consider when planning ahead.

- UEFI vs. legacy BIOS, can we recognize automatically in installer?
- Assets drive
    - Share in the network (SMB, AFP, FTP) with proper authentication
    - Sync across all Tooloop boxes in a network using [Syncthing](https://syncthing.net/)
    - [Avahi](http://www.avahi.org/)?
    - Clever mounting/workflow for internal and external drive (external SATA or CFAST)
- Watchdog for the application (more than the poor man’s thing in the [How To](how-to)), is a systemd service good for this?
- Use fail2ban to block brute force attacks on SSH? AT least we don’t use the standard port.
- Check whether we can use stuff from [Steam OS](http://steamcommunity.com/groups/steamuniverse/discussions/1/648814395741989999/)
    - Xcompmgr
    - Factory reset from recovery partition
    - Graphics drivers!
- Kernal flags? SSD optimization? (check the [PC Engine dudes](https://github.com/ssinyagin/pcengines-apu-debian-cd))
- Nice greeter app as autostart presentation; include a “First steps” dialog so the user is guided through first configuration.
- Secure/harden the system ([Securing Debian Manual](https://www.debian.org/doc/manuals/securing-debian-howto/))
