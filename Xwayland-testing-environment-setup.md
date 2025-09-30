# Xwayland Testing Setup

This page details the instructions for setting up Xwayland testing on Fedora (Fedora 42 at the time of this writing).

# Dependencies

```
sudo dnf update
sudo dnf install @development-tools
sudo dnf install @rpm-development-tools
sudo dnf install fedpkg
sudo dnf builddep -y xorg-x11-server-Xwayland
```

## Prepare sources and RPM build tree
```
sudo dnf download --source xorg-x11-server-Xwayland 
rpmdev-setuptree
rpm -ivh xorg-x11-server-Xwayland-*.src.rpm
```
should yield the following files
```
~/$ tree rpmbuild
.
├── BUILD
├── RPMS
├── SOURCES
│   └── xwayland-24.1.8.tar.xz
├── SPECS
│   └── xorg-x11-server-Xwayland.spec
└── SRPMS
```

## Obtain patch and move it to SOURCES
```
curl -L "https://gitlab.freedesktop.org/xorg/xserver/-/merge_requests/<ID>.patch" -o ~/rpmbuild/SOURCES/mypatch.patch
```
replace <ID> with the merge request number

## Declare patch in spec
If "%autosetup% is not present in the Xwayland spec file 
```
(vim ~/rpmbuild/SPECS/xorg-x11-server-Xwayland.spec)
add the following line after %endif that holds Source0 and before %prep:
patch mypatch.patch
```
