This is a quick guide to help you gather the information necessary to file a good bug report.

## Where's the Problem?
**Third-party issues:**
  * Control panel settings (e.g. button mapping, display mapping, etc.) are mis-applied.
  * Control panel layout is broken.
  * Any control panel issue for desktop environments other than GNOME, Unity, or Cinnamon.

Third-party issues should be filed with the relevant project's upstream. Likely places include [GNOME Control Center bugs](https://gitlab.gnome.org/GNOME/gnome-control-center/issues), [Unity Control Center bugs](https://bugs.launchpad.net/ubuntu/+source/unity-control-center), and [Cinnamon Control Center bugs](https://github.com/linuxmint/cinnamon-control-center/issues). KDE and other projects have their own bug trackers as well.

**Database issues:**
  * The device works, but is not detected by the GNOME/Unity/Cinnamon control panel (a "No tablet detected" or "No stylus detected" message).
  * The GNOME/Unity/Cinnamon control panel detects the device, but it has incorrect information.

All database bugs should be filed against **[libwacom](https://github.com/linuxwacom/libwacom/issues)**

**Xorg / xsetwacom issues:**
  * The device works but is mis-configured.
  * The device works but graphics applications like GIMP, Krita, MyPaint, or Inkscape behave incorrectly.
  * The `xsetwacom` utility is not working properly.
  * The device works but is not listed in the output of `xsetwacom`
  * The device does not work but is listed in the output of `grep -H "" /sys/module/*wacom*/drivers/*/*/input/*/name`

All Xorg / xsetwacom bugs should be filed against **[xf86-input-wacom](https://github.com/linuxwacom/xf86-input-wacom/issues)**

* **Kernel issues:**
  * The device works and shows up in `xsetwacom`, but behaves incorrectly in all programs -- not just graphics applications.
  * The device does not work at all.
  * The device is not listed in the output of `grep -H "" /sys/module/*wacom*/drivers/*/*/input/*/name`
  * Nothing is listed in the output of `ls /sys/module/ | grep wacom`.

All kernel bugs should be filed against **[input-wacom](https://github.com/linuxwacom/input-wacom/issues)**

## What Logs to Gather?
The [sysinfo.sh script](https://github.com/linuxwacom/wacom-hid-descriptors/blob/master/scripts/sysinfo.sh) from our wacom-hid-descriptors repository can be used to gather system information. When filing a bug, please run the script and attach its output for review.