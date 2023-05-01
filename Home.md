Welcome to the xf86-input-wacom wiki!

This package provides the X.Org X11 driver for Wacom and Wacom-like tablets. 

The goal is for Wayland to replace the X server on the majority of Linux desktops, and thus this driver is now in maintenance mode. However, this driver is still maintained for bugfixes, and you may need it to fix a specific issue you are having with your device. Please check the release notes and the change log to see if your issue has been addressed. 

There are a few methods to help you determine if you are running a Wayland environment or an Xorg environment. The environmental variable $XDG_SESSION_TYPE will let you know the basic type of your environment (`$echo $XDG_SESSION_TYPE`). More specifically the tool [xiswayland](https://gitlab.freedesktop.org/xorg/app/xisxwayland) (optionally with the --verbose argument) can help you determine whether the X server in use is Xwayland.


