New in v2.1. DenyHosts now allows you to create a file, *restricted-usernames* in the DenyHosts *WORK_DIR*. The contents of this optional file should contain one username per line. Each username listed is considered to be a restricted account or simply, any username that satisfies these scenarios:

-   An account that does not allow logins (such as *lpd*)
-   An account that should never login via ssh (such as *mysql*)
-   A ficticious username that often is associated with hackers (such as *toor*)

Any username listed in the *restricted-usernames* file will be subject to the *DENY_THRESHOLD_RESTRICTED* configuration setting (by default this will be set to *DENY_THRESHOLD_ROOT*).

To aid in creating a suitable *restricted-usernames* file there are currently 2 scripts in the *scripts* subdirectory:

-   *restricted_from_passwd.py* will parse the /etc/passwd file, find each of the usernames that have */sbin/nologin*, */sbin/halt* or */sbin/shutdown* shells and output them to the console. You can either cut-and-paste these into *restricted-usernames* or redirect the output to this file.
-   *restricted_from_invalid.py* will parse DenyHosts invalid login attempts file and find the most frequently attacked user accounts on your system. You must provide your WORK_DIR setting on the command line so that this script can locate the necessary file to parse, namely *users-invalid*. You can also specify the number of usernames to display, the default is 10.

**Note:** This *restricted-usernames* file is loaded at start-up time so any changes you make while the DenyHosts daemon is still running will not take effect until you restart the daemon.