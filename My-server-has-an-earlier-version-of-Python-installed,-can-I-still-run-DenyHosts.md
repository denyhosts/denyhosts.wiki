DenyHosts requires Python v2.6 or later. If you are using an earlier version of Python then you should install a newer version of Python on your system. Multiple versions of Python can safely co-exist on your server so you do not need to worry about breaking any dependencies. You should obtain the latest version of Python and install it on your system. Depending on the method of download, your latest Python executable is typically installed in /usr/local/bin or /usr/bin.
If you downloaded version Python v2.6, then the executable is python2.6. If you downloaded Python v2.7 then the executable is python2.7.

If you will be using DenyHosts in daemon mode, then you will need to edit the daemon-control-dist script. You will want to copy this file to "daemon-control" such that future DenyHosts upgrades will preserve your edits.

`$ cp daemon-control-dist daemon-control`

Assuming you installed Python v3.6 and the executable is in /usr/bin then you will need to make the following changes to your daemon-control script:
```
Line #	From	To
1	#!/usr/bin/env python	#!/usr/bin/python3.6
22	PYTHON_BIN = "/usr/bin/env python"	PYTHON_BIN = "/usr/bin/python3.6"
```
You may need to modify the above paths to reflect the actual installation location and version of Python that you installed.

If you are not using DenyHosts in daemon mode then to execute DenyHosts you would do the following:

$ python3.6 denyhosts ... args...

-or-

$ python2.7 denyhosts ... args...