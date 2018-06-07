## xf86-input-wacom ##
This section describes how to do a new xf86-input-wacom release. VERSION stands for the new version (e.g. 0.10.3), OLDVERSION for the previous version (e.g. 0.10.2).

0. Change configure.ac to reflect the new version number and commit: '''git commit -sm "wacom VERSION" configure.ac''' You ''must not'' have uncommitted changes when releasing a new version.
0. Run '''autoreconf -iv''' or '''autogen.sh''', build and install the driver. Verify that the new version shows in the Xorg.log.
0. Run '''make distcheck'''. Verify the name of the tarball (xf86-input-wacom-VERSION.tar.bz2). If make distcheck fails, reset with '''git reset --hard HEAD~1''' and resolve the bugs first.
0. Tag the module: '''git tag -m "xf86-input-wacom VERSION" -s xf86-input-wacom-VERSION
0. Push to the remote: '''git push origin master'''
0. Run the release script: '''sh release.sh'''. This script will push the tag and upload the tarball to the remote.
0. Type up a short announce email summarising the new features in this version and append the git shortlog: '''git shortlog xf86-input-wacom-OLDVERSION..xf86-input-wacom-VERSION'''
0. '''Sign off the email''' and send it to the [mailing lists](https://github.com/linuxwacom/input-wacom/wiki/Mailing-lists-and-Support)
0. Legacy (Change the default download on Sourceforge to be the newly-uploaded tarball)
0. Close all Sourceforge and Github bugs that were fixed in this release by setting the status to "closed-fixed" and posting the following message: "Fix available in xf86-input-wacom <version>"

Note that it may take a while until the uploaded tarballs are available through the download links.