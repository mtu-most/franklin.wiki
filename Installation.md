To install Franklin, you should run Debian, or one of its derivatives.  To create a package from this source, install devscripts and run make.  This will probably complain about missing dependencies; install those first.  When it finishes, it creates (among other things) several files with the deb extension in /tmp.  If your user is allowed to use sudo, it will install them as a final step.  If your user isn't allowed to use sudo, or you abort this step, you can manually install the packages by running as root:

    dpkg --install /tmp/*.deb

Dependencies that are not in the Debian archive are from https://github.com/wijnen/ and are downloaded and built as part of the make process.  They are:

 1. python-fhs
 1. python-network
 1. python-websockets

They need to be (and are) installed in that order.

If the installation succeeded, you should be able to connect to https://localhost:8000 and see an empty page.  When connecting to https://localhost:8000/admin there is a "show setup" box.  If you check it, you should see a grey box for every potential 3-D printer on your computer.

If the page misbehaves, reloading usually fixes the problem.  However, it shouldn't misbehave so please open an issue on github if it does, explaining what you expected and what happened instead.