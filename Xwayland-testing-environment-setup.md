# Xwayland Testing Setup

This page details the instructions for setting up Xwayland testing on Fedora (Fedora 42 at the time of this writing).

# Dependencies

```
sudo dnf update
sudo dnf install @development-tools
sudo dnf install @rpm-development-tools
sudo dnf install fedpkg
sudo dnf builddep -y xorg-x11-server-Xwayland
sudo dnf download --source xorg-x11-server-Xwayland 
```
