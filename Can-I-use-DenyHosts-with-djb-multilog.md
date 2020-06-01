DenyHosts v0.9.9 (and greater) supports DJB's multilog output format. The output format appears as:

```
@4000000042f4e1d3057febbc Failed password for invalid user network ...
@4000000042f4e1d305800ee4 Connection closed by ...
```

In order for DenyHosts to easily parse this log format, simply edit your denyhosts.cfg file and add the following line:

```SSHD_FORMAT_REGEX = @.\*? (?P\<*message\>*.\*)```