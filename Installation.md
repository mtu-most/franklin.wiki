To install Franklin, you should run Debian.  To create a package from this source, install devscripts and follow the instruction on https://people.debian.org/~wijnen/mypackages.html in the top source directory.  This will probably complain about missing dependencies; install those first.  When it finishes, it creates (among other things) a file with the deb extension in /tmp.  To install that, run

    dpkg -i /tmp/*.deb

Dependencies that are not in the Debian archive are from https://github.com/wijnen/ and are built and installed like this source.  They are:

 1. python-fhs
 1. python-network
 1. python-websockets

Install them in that order.

If the installation succeeded, you should be able to connect to https://localhost:8000 and see an empty page.  When connecting to https://localhost:8000?setup=1 , you should see a grey box for every potential 3-D printer on your computer.

If the page misbehaves, reloading usually fixes the problem.  However, it shouldn't misbehave so please open an issue on github if it does, explaining what you expected and what happened instead.