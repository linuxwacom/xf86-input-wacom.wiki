## xf86-input-wacom ##

This section describes how to do a new xf86-input-wacom release. VERSION stands for the new version (e.g. 0.10.3), OLDVERSION for the previous version (e.g. 0.10.2). The release process is identical for libwacom, just replace "xf86-input-wacom" with the "libwacom".

1. Edit `configure.ac` and change the version number. Commit with `git commit -sm "wacom VERSION" configure.ac` You **must not** have uncommitted changes when releasing a new version.
1. Run `autoreconf -iv` or `autogen.sh`, build and install the driver. Verify that the new version shows in `~/.local/share/xorg/Xorg.0.log`.
1. Run `make distcheck`. If make distcheck fails, reset with `git reset --hard HEAD~1` and resolve the bugs first.
1. Tag the module: `git tag -m "xf86-input-wacom VERSION" -s xf86-input-wacom-VERSION`. This will ask for your gpg key to do a signed tag.
1. Push to the remote: `git push origin master`
1. Run the release script: `sh release.sh --github GITHUB_USER_NAME:GITHUB_KEY .` (note the '.' path). This script push the tag, generate and upload the tarballs to the remote, and generate an announce email. Run with `--dry-run` for testing purposes where needed. Also see below.
1. Use the `xf86-input-wacom.announce` email template, add a few paragraphs summarizing the new features in this version.
1. **Sign the email** and send it to the [mailing lists](https://github.com/linuxwacom/input-wacom/wiki/Mailing-lists-and-Support)
1. Close all Github issues that were fixed in this release by setting the status to "closed-fixed" and posting the following message: "Fix available in xf86-input-wacom <version>"

Note that it may take a while until the uploaded tarballs are available through the download links.

#### Release script Parameters ####
| Parameter | Value | Exaplanation |
| ---------- | ---------- | ---- |
| <code>--github</code> |  `<your Github username>` | If you do not use 2 Factor Authentication (2FA), you will be prompted for your password. If you use 2FA you need to append ":KEY" to your username where ":KEY" is an authentication token you can generate here: https://github.com/settings/tokens |
| | 'dot' (<code>.</code>) | takes the place of the project name |