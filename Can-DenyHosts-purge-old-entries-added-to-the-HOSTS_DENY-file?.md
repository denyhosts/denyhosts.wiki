DenyHosts v0.8.0 (and greater) offers the ability to remove old entries from the _HOSTS_DENY_ file (eg. /etc/hosts.deny). You must set the _PURGE_DENY_ parameter in your configuration file and invoke DenyHosts with the _--purge_ command line flag:

```$ denyhosts.py --purge```

When DenyHosts is run with the --purge flag it locates entries in the HOSTS_DENY file that have been previously timestamped by DenyHosts that have exceeded the PURGE_DENY value using the following algorithm:

1. _HOSTS_DENY_ is backed up to a file named _HOSTS_DENY.purge.bak_
2. a temp file is created, _HOSTS_DENY.purge.tmp_
3. the _HOSTS_DENY_ is parsed and each non-expired entry and each non-timestamped entry will be written to _HOSTS_DENY.purge.tmp_
4. each _HOSTS_DENY_ that has expired (based on _PURGE_DENY_) will not be written to _HOSTS_DENY.purge.tmp_
5. after all lines are parsed if at least one entry was not written to _HOSTS_DENY.purge.tmp_ (that is, no entries were expired) then _HOSTS_DENY.purge.tmp_ will be deleted and no further processing will be performed.
6. otherwise, _HOSTS_DENY.purge.tmp_ is moved to HOSTS_DENY (atomically-- such that even in the case of failure, the _HOSTS_DENY_ should always be present). In the event of a catastrophic emergency, you can manually move the _HOSTS_DENY.purge.bak_ back to _HOSTS_DENY_.

The _PURGE_DENY_ value is given as a [time specification](https://github.com/denyhosts/denyhosts/wiki/What-time-values-are-appropriate-for-PURGE_DENY,-DAEMON_SLEEP,-DAEMON_PURGE%3F).

* _PURGE_DENY_ = # an empty value disables the purge facility
* _PURGE_DENY_ = 1h # purge entries older than one hour
* _PURGE_DENY_ = 20m # purge entries older than twenty minutes
* _PURGE_DENY_ = 31d # purge entries older than 31 days
* _PURGE_DENY_ = 2w # purge entries older than two weeks
* _PURGE_DENY_ = 1y # purge entries older than one year

Entries in _HOSTS_DENY_ that were added before the _PURGE_DENY_ value was defined (for example, if you upgraded from a previous version of DenyHosts or you have just decided to enable the purge functionality) will not be impacted by the --purge flag. However, if you wish for these "legacy" _HOSTS_DENY_ entries to be subject to expiration then you will need to migrate your _HOSTS_DENY_ data.

Once _PURGE_DENY_ has been configured to a non-empty value, DenyHosts will automatically timestamp each record that is added to HOSTS_DENY. If _PURGE_DENY_ is empty then DenyHosts will not timestamp the records added to HOSTS_DENY.