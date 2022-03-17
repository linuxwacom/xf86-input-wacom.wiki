This page provides information on several well known issues. If you are affected by one of these issues, please follow the instructions to file a bug report or be notified of updates.

| Issue | Details |
|-|-|
| The device works, but is not detected by the GNOME/Unity/Cinnamon control panel (a "No tablet detected" or "No stylus detected" message). | [More information...](#no-tablet-detected)
| I have multiple mouse pointers. | [More information...](#multiple-cursors) |
| My Wacom Intuos (CTL-4100 or CTL-6100) seems to be miscalibrated and has a dimmed status LED. | [More information...](#android-misdetect) |
| The pen sometimes doesn't work or is offset when using some Qt-based applications. | [More information...](#qt-offset-bug) |
| My tablet buttons are set up in the wrong order in GNOME. | [More information...](#gnome-bamboo-buttons) |
| My tablet stops working a few seconds / minutes after logging in, and "endpoint stalled or request not supported" is logged. | [More information...](#fwupd-bug) |
| My PC's integrated touchscreen / pen stop working after it suspends. | [More information...](#s3-suspend-bug) |

## Details

<a name="no-tablet-detected"></a>
### Issue: The device works, but is not detected by the GNOME/Unity/Cinnamon control panel (a "No tablet detected" or "No stylus detected" message).

**Description:** This is most likely due to a missing tablet definition in your "libwacom" database. The GNOME Control Center (as well as its Unity and Cinnamon forks) relies on this database to get information about your tablet like how many buttons are present, if it is integrated into a display, etc. If your distribution ships an out-of-date version of this database, the control panel will display a "No tablet detected" message. This often happens to users of tablets newer than their distribution and tablet PC users.

**Steps to take:**
1. Run `libwacom-list-local-devices`. If your tablet is listed, the libwacom database recognizes your tablet and you have a different issue (note that the "Wacom Serial Tablet WACf0004" entry that is sometimes printed out is probably *not* your tablet, unless you are using a *very* old tablet PC). In this case, you might be affected by [this well-known Ubuntu issue](https://bugs.launchpad.net/ubuntu/+source/unity-control-center/+bug/1575887). If even that bug does not seem correct, please [file an issue upstream](https://gitlab.gnome.org/GNOME/gnome-control-center/issues).

2. If your tablet wasn't listed, [search the libwacom bug database](https://github.com/linuxwacom/libwacom/issues) for your device and file a new issue if not found. We'll let you know if the latest version of the database includes your tablet, or if we need to make an update.


<a name="multiple-cursors"></a>
### Issue: I have multiple mouse pointers.

**Description:** If your system is running a Wayland-based session instead of an X11-based session, multiple pointers can appear. The Wayland compositor used in the GNOME desktop (and its forks) renders one pointer for the mouse and a separate pointer that appears and disappears whenever a pen is brought into proximity. This is by design and not considered an issue.

**Steps to take:** This is not a bug, but you can return to a classic Xorg session with the following steps.
1. Log out
2. Click your name at the login screen
3. Click the gear icon next to to the "Sign In" button.
4. Select "GNOME on Xorg"
5. Type in your password and press Enter.

<a name="android-misdetect"></a>
### Issue: My Wacom Intuos (CTL-4100 or CTL-6100) seems to be miscalibrated and has a dimmed status LED

**Description:** When a Wacom Intuos CTL-4100 or CTL-6100 is connected to a Linux system, it may briefly work before its status LED dims and the pointer begins to behave as through it is miscalibrated. The left half of the tablet is mapped to the desktop and the right half pins the pointer to the right edge. If the `xsetwacom list` command is run, the device shows up as a "Wacom Co.,Ltd. Intuos" device instead of a "Wacom Intuos" device.

This is caused by the tablet mis-detecting the Linux OS as Android, which some firmware versions have special support for. When the tablet is in its "Android mode" it will dim its status LED and report data in a different incompatible format. The tablet's USB vendor ID as reported by `lsusb` will also change from 0x056A to 0x2D1F.

**Affected models:**
| Name  | Model Name | VID:PID |
| ------------- | ------------- |------------- |
| Wacom Intuos M  | CTL-6100  |056a:0375  |
| Wacom Intuos BT M  | CTL-6100WL  |056a:0378  |
| Wacom Intuos S  | CTL-4100  |056a:0374  |
| Wacom Intuos BT S  |CTL-4100WL  |056a:0376  |

**Steps to take:**
You can manually switch the tablet back into "PC mode" by holding down the two outermost ExpressKeys for 3-4 seconds. Note that if the tablet is already in "PC mode", doing this will switch it into "Android mode". This issue should be resolved once your distribution starts shipping version 1.6.2 or later of fwupd.

![Graphic illustration of how to switch modes](https://raw.githubusercontent.com/wiki/linuxwacom/xf86-input-wacom/images/android-pc-switch.png)

**References:**
* https://www.wacom.com/en-us/support?guideTitle=How-can-I-manually-switch-the-Wacom-Intuos-into-Android-mode%3F&guideId=016-549
* https://community.wacom.com/making-your-wacom-intuos-mobile-introducing-android-compatibility/
* [【はじめに】Android端末でペンタブレット(Wacom Intuos)を使用する方法](https://www.wacom.com/ja-jp/support?guideTitle=%E3%80%90%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB%E3%80%91Android%E7%AB%AF%E6%9C%AB%E3%81%A7%E3%83%9A%E3%83%B3%E3%82%BF%E3%83%96%E3%83%AC%E3%83%83%E3%83%88(Wacom-Intuos)%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95&guideId=015-927)
* https://github.com/linuxwacom/input-wacom/issues/149

<a name="qt-offset-bug"></a>
### Issue: The pen sometimes doesn't work or is offset when using some Qt-based applications.

**Description:** When using some Qt-based applications (LibreOffice, VLC, VirtualBox, OBS, Gwenviewer, Kontact, etc.) the pen may not work or have an offset within some portions of the program. This bug was introduced in Qt 5.13/5.12.4 and affects the "embedded windows" used by a limited number of programs. It is expected to be fixed in Qt 5.14.1, though note that some applications may not use the system-installed version of Qt, so the issue could persist in limited cases even after receiving the update.

**Steps to take:**
You can work around this issue by running the affected program from the command-line with a special environment flag. Use `QT_XCB_TABLET_LEGACY_COORDINATES=1 <program>` to run the program instead.

**References:**
* https://github.com/linuxwacom/xf86-input-wacom/issues/93
* https://bugreports.qt.io/browse/QTBUG-77826

<a name="gnome-bamboo-buttons"></a>
### Issue: My tablet buttons are set up in the wrong order in GNOME.

**Description:** When using the GNOME Control Center to configure the buttons on your Bamboo or (non-pro) Intuos tablet, the UI may highlight a different button that what you are pressing. One of the buttons may not even highlight any UI element. This bug is caused by these devices sending a different set of buttons than GNOME is expecting to receive. GNOME expects to see X11 mouse buttons 1, 2, 3, and 8 from a four-button tablet; Bamboo tablets actually send buttons 1, 3, 8, and 9. The different button numbering is intentional to make Bamboo tablets more usable out of the box in non-GNOME environments. Until GNOME supports the modified button numbering used by these tablets, its Control Center will not be compatible out of the box.

**Steps to take:**
As a workaround, you may be able to use the [wacom-gnome-compat.sh script](https://gist.github.com/jigpu/fde784840ba5731726e7382952b0d5ed) to generate an xorg.conf.d configuration snippet that will have our driver send GNOME-compatible events. Run the script and then press each of the buttons on your tablet from top to bottom (or left to right). When all buttons have been pressed, press the `q` key. The script will run a series of xsetwacom commands to configure the tablet to send a GNOME-compatible set of buttons. Test that the order is correct in the GNOME Control Center, re-running the command with a different sequence of button presses if not. If the order is correct you can save the generated xorg.conf.d snippet into `/etc/X11/xorg.conf.d` to make the change permanent.

**References:**
* https://github.com/linuxwacom/input-wacom/issues/191

<a name="fwupd-bug"></a>
### Issue: My tablet stops working a few seconds / minutes after logging in, and "endpoint stalled or request not supported" is logged.

**Description:** Your tablet may work for a short time prior to logging in, but after logging in it works momentarily and then stops. If you check your system logs, you see an "endpoint stalled or request not supported" message (e.g. by running run `sudo journalctl -b0 --grep="endpoint stalled or request not supported"`). This indicates that the system's fwupd daemon may be conflicting with your tablet. It has been known to occur with limited combinations of tablet and operating system (e.g. MobileStudio Pro with CentOS 8.1).

**Steps to take:**
To confirm if a fwupd conflict is the cause of the problem, you can edit `/etc/fwupd/daemon.conf` and add the Wacom plugins to the blacklisted: `BlacklistPlugins=wacomhid;wacom_raw;wacom_usb`). After making the change, reboot the system and see if the issue persists. If it does, the issue is likely not with fwupd; please file an issue at https://github.com/linuxwacom/xf86-input-wacom/issues/ with all your details.

**References:**
* https://github.com/fwupd/fwupd/issues/882
* https://github.com/linuxwacom/input-wacom/issues/189

<a name="s3-suspend-bug"></a>
### Issue: My PC's integrated touchscreen / pen stop working after it suspends.

**Description:**
Some tablet PCs with a built-in Wacom AES sensor (touchscreen / pen) may have the hardware stop working after a suspend and resume cycle. The issue most often occurs when suspending by closing the lid, but may also happen in other circumstances. If the output of `lsusb` is compared before and after, the Wacom device will be missing from the output when this issue occurs. The issue appears to be caused by a bug in the system's embedded controller firmware which fails to restore power to the device after waking from S3 sleep. Lower sleep states like S2idle do not appear to be affected.

**Steps to take:**
There are a few possible workarounds for this issue:

* **Workaround 1: Set the sleep state to "Windows" in the BIOS.** This option appears to be available for several Lenovo models.
    1. Enter your system's BIOS
    2. Search for a setting named "Sleep State" (or something similar).
    3. Ensure it is set to "Windows", or a value which mentions S2idle rather than S3.
    4. Reboot and see if the issue is fixed.
* **Workaround 2: Change the `mem_sleep` parameter to s2idle.** This option may be required if there is no way to change the sleep behavior in the BIOS, but will cause additional power drain while sleeping.
    1. Run `cat /sys/power/mem_sleep`. Its output should look something like `s2idle shallow [deep]`
    2. If "s2idle" is in the output and not already surrounded by brackets, run `echo s2idle | sudo tee /sys/power/mem_sleep`
    3. Re-run `cat /sys/power/mem_sleep` and verify that s2idle is now surrounded by brackets.
    4. Suspend the system and see if the issue is fixed.
    5. If the issue is fixed, you will need to add `mem_sleep_default=s2idle` to your kernel's boot command-line. See your distribution's documentation for editing the kernel command-line in GRUB or whichever bootloader your system uses.
* **Workaround 3: Quickly close and re-open the device.** This option is may allow you to temporarily get the sensor working again without any system changes.
    1. If the sensor has stopped working after suspend:
    2. Close the lid and then "quickly" open the lid again.
    3. If done properly the system may re-detect the sensor, do a short suspend/resume cycle, and then leave the sensor in a working state.

**References:**
* https://github.com/linuxwacom/input-wacom/issues/110#issuecomment-769583270
* https://bugzilla.kernel.org/show_bug.cgi?id=203667
* https://github.com/linuxwacom/input-wacom/issues/110#issuecomment-770354471
* https://wiki.archlinux.org/index.php/Lenovo_ThinkPad_X1_Yoga_(Gen_3)#Fix_touchscreen_after_resume