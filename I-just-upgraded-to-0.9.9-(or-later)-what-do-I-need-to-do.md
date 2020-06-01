If you are upgrading to v0.9.9 (or later) from DenyHosts 0.8.0 through 0.9.8 *and* you have previously set *PURGE_DENY* in your configuration file then you **must** do the following:

To upgrade your *HOSTS_DENY* file to the new timestamped format you must first invoke denyhosts with the *--upgrade099* flag.

```$ denyhosts.py --upgrade099```

Versions between 0.8.0 and 0.9.8 added a comment-timestamp (when *PURGE_DENY* was set) that caused tcp_wrappers to report an error. DenyHosts 0.9.9 fixes this problem by upgrading the entries of *HOSTS_DENY* to an alternative format which should prevent errors from being reported.

If you are upgrading from a version prior to 0.8.0 *or* have not yet set *PURGE_DENY* then there is no need to upgrade. If you wish to now set *PURGE_DENY* for the first time then you should run DenyHosts with the [--migrate](#migrate) flag rather than the --upgrade099 flag.