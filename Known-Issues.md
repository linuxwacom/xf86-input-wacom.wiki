This page provides information on several well known issues. If you are affected by one of these issues, please follow the instructions to file a bug report or be notified of updates.

| Issue | Details |
|-|-|
| The device works, but is not detected by the GNOME/Unity/Cinnamon control panel (a "No tablet detected" or "No stylus detected" message). | [More information...](#no-tablet-detected)
| I have multiple mouse pointers. | [More information...](#multiple-cursors) |

## Details

<a name="no-tablet-detected"></a>
### The device works, but is not detected by the GNOME/Unity/Cinnamon control panel (a "No tablet detected" or "No stylus detected" message).

**Description:** This is most likely due to a missing tablet definition in your "libwacom" database. The GNOME Control Center (as well as its Unity and Cinnamon forks) relies on this database to get information about your tablet like how many buttons are present, if it is integrated into a display, etc. If your distribution ships an out-of-date version of this database, the control panel will display a "No tablet detected" message. This often happens to users of tablets newer than their distribution and tablet PC users.

**Steps to take:**
1. Run `libwacom-list-local-devices`. If your tablet is listed, the libwacom database recognizes your tablet and you have a different issue (note that the "Wacom Serial Tablet WACf0004" entry that is sometimes printed out is probably *not* your tablet, unless you are using a *very* old tablet PC). In this case, you might be affected by [this well-known Ubuntu issue](https://bugs.launchpad.net/ubuntu/+source/unity-control-center/+bug/1575887). If even that bug does not seem correct, please [file an issue upstream](https://gitlab.gnome.org/GNOME/gnome-control-center/issues).

2. If your tablet wasn't listed, [search the libwacom bug database](https://github.com/linuxwacom/libwacom/issues) for your device and file a new issue if not found. We'll let you know if the latest version of the database includes your tablet, or if we need to make an update.


<a name="multiple-cursors"></a>
### I have multiple mouse pointers.

**Description:** If your system is running a Wayland-based session instead of an X11-based session, multiple pointers can appear. The Wayland compositor used in the GNOME desktop (and its forks) renders one pointer for the mouse and a separate pointer that appears and disappears whenever a pen is brought into proximity. This is by design and not considered an issue.

**Steps to take:** This is not a bug, but you can return to a classic Xorg session with the following steps.
1. Log out
2. Click your name at the login screen
3. Click the gear icon next to to the "Sign In" button.
4. Select "GNOME on Xorg"
5. Type in your password and press Enter.