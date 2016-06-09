# BeagleBone Images
If you have a BeagleBone, pre-built images are available on http://most.mse.mtu.edu/franklin/.  See the readme there for details on how to install them.

# Automated Package Build and Install
To install Franklin, you should run Debian, or one of its derivatives.  To create a package from this source, install devscripts and run make.  This will probably complain about missing dependencies; install those first.  When it finishes, it creates (among other things) several files with the deb extension in /tmp.  If your user is allowed to use sudo, it will install them as a final step.  If your user isn't allowed to use sudo, or you abort this step, you can manually install the packages by running as root:

    dpkg --install /tmp/*.deb

Dependencies that are not in the Debian archive are from https://github.com/wijnen/ and are downloaded and built as part of the make process.  They are:

 1. python-fhs
 1. python-network
 1. python-websocketd

They need to be (and are) installed in that order.  (Note that the installed packages are named ``python3-*``.)

If the installation succeeded, you should be able to connect to https://localhost:8000 and see an empty page.  When connecting to https://localhost:8000/admin there is a "show setup" box.  If you check it, you should see a grey box for every potential 3-D printer on your computer (specifically, for every serial port that is accessible).

Note for Raspberry Pi users: The Pi doesn't support IPv6, and that breaks the default setup for Franklin.  As a workaround, it can be disabled by passing ``--address 0.0.0.0`` on the commandline.  When running as a service, this is done by adding to /etc/default/franklin: ``ADDRESS=0.0.0.0``

If the page misbehaves, reloading usually fixes the problem.  However, it shouldn't misbehave so please open an issue on github if it does, explaining what you expected and what happened instead.  If possible, also include how to reproduce the problem.

# Debugging
If you want to see error and debugging messages, or try out changes in the code, you can run Franklin from the commandline.  You will want to do this from the source directory, so make sure that it uses your changed code.  First, make sure that the cdriver is compiled by going to server/cdriver and running ``make``.  Then go to the ``server`` directory and run ``./server.py``.  It uses the file named franklin-cdriver, which by default is a link to a wrapper that calls valgrind (so make sure you have valgrind installed).  If you want to see the websockets communication, set the DEBUG environment variable to 2 or higher.  See its documentation (in /usr/share/doc/python3-websocketd/html/index.html) for details.  If you want to disable encryption, you can also pass ``--tls False`` on the commandline.

Note that firmware that is flashed from the interface will use the hex files in the installed location, unless it can find them in ``server/firmware/*.hex``.  For this reason, there is a firmware directory in the server directory with links to the hex files.  Run "make" in that directory to (re)build all the firmware versions.

To enable more debugging data, uncomment one of the defines at the start of serial.cpp in cdriver and rebuild it, then restart the server.