To install Franklin, you should run Debian, or one of its derivatives.  To create a package from this source, install devscripts and run make.  This will probably complain about missing dependencies; install those first.  When it finishes, it creates (among other things) several files with the deb extension in /tmp.  If your user is allowed to use sudo, it will install them as a final step.  If your user isn't allowed to use sudo, or you abort this step, you can manually install the packages by running as root:

    dpkg --install /tmp/*.deb

Dependencies that are not in the Debian archive are from https://github.com/wijnen/ and are downloaded and built as part of the make process.  They are:

 1. python-fhs
 1. python-network
 1. python-websocketd

They need to be (and are) installed in that order.  (Note that the installed packages are named ``python3-*``.)

If the installation succeeded, you should be able to connect to https://localhost:8000 and see an empty page.  When connecting to https://localhost:8000/admin there is a "show setup" box.  If you check it, you should see a grey box for every potential 3-D printer on your computer.

Note for Raspberry Pi users: The Pi doesn't support IPv6, and that breaks the default setup for Franklin.  As a workaround, it can be disabled by passing ``--address 0.0.0.0`` on the commandline.  When running as a service, this is done by adding to /etc/default/franklin: ``ADDRESS=0.0.0.0``

If the page misbehaves, reloading usually fixes the problem.  However, it shouldn't misbehave so please open an issue on github if it does, explaining what you expected and what happened instead.

# Debugging
If you want to see error and debugging messages, or try out changes in the code, you can run Franklin from the commandline.  You will want to do this from the source directory, so make sure that it uses your changed code.  First, make sure that the cdriver is compiled by going to server/cdriver_src and running ``make``.  Then go to the ``server`` directory and create a link: ``ln -s cdriver_src/cdriver .`` and run ``./server.py``.  If you want to run cdriver in valgrind, make the link to ``cdriver_src/vg`` instead (and make sure you have valgrind installed).  If you want to see the websockets communication, set the DEBUG environment variable to 2 or higher.  See its documentation (in /usr/share/doc/python3-websocketd/html/index.html) for details.  If you want to disable encryption, you can also pass ``--tls False`` on the commandline.

Note that firmware that is flashed from the interface will use the hex files in the installed location, unless it can find them in ``server/firmware/*.hex``.  So you either need to install the package, or create that directory and fill it with links to ``../../firmware/build-*/*.hex`` (and build those files there), if you make changes in the firmware directory.