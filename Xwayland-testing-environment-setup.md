# Xwayland Testing Setup

This page details the instructions for setting up Xwayland testing on Fedora (Fedora 42 at the time of this writing).

# Dependencies

`sudo dnf update`
`sudo dnf install @development-tools`
`sudo dnf install @rpm-development-tools`
`Sudo dnf install -y dnf-plugin-core`
`Sudo dnf builddep -y xorg-x11-server-Xwayland`
`sudo dnf intall git meson ninja-build`
`sudo dnf download --source xorg-x11-server-Xwayland`