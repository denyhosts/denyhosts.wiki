## General
[What is DenyHosts?](https://github.com/denyhosts/denyhosts/wiki/What-is-DenyHosts)

[Who should use DenyHosts?](https://github.com/denyhosts/denyhosts/wiki/Who-should-use-DenyHosts%3F)

[Who wrote DenyHosts?](https://github.com/denyhosts/denyhosts/wiki/Who-wrote-DenyHosts%3F)

[What steps can I take to make sshd more secure?](https://github.com/denyhosts/denyhosts/wiki/What-steps-can-I-take-to-make-sshd-more-secure%3F)

[What was the motivation behind DenyHosts?](https://github.com/denyhosts/denyhosts/wiki/What-was-the-motivation-behind-DenyHosts%3F)

[How does DenyHosts work?](https://github.com/denyhosts/denyhosts/wiki/How-does-DenyHosts-work)

[I just installed DenyHosts and receive a SyntaxError: invalid syntax. What happened?](https://github.com/denyhosts/denyhosts/wiki/I-just-installed-DenyHosts-and-receive-a-SyntaxError:-invalid-syntax.-What-happened)

[My server has an earlier version of Python installed, can I still run DenyHosts?](https://github.com/denyhosts/denyhosts/wiki/My-server-has-an-earlier-version-of-Python-installed,-can-I-still-run-DenyHosts)

[The DenyHosts logo is cool, who designed it?](https://github.com/denyhosts/denyhosts/wiki/The-DenyHosts-logo-is-cool,-who-designed-it)

[Are there other tools similar to DenyHosts?](https://github.com/denyhosts/denyhosts/wiki/Are-there-other-tools-similar-to-DenyHosts)

## Installing DenyHosts

[CentOS](https://github.com/denyhosts/denyhosts/wiki/Centos-Install-Guide)

[Debian](https://github.com/denyhosts/denyhosts/wiki/Debian-Install-Guide)

## Configuring DenyHosts

[How do I configure DenyHosts?](https://github.com/denyhosts/denyhosts/wiki/How-do-I-configure-DenyHosts)

[How do I configure cron for DenyHosts use?](https://github.com/denyhosts/denyhosts/wiki/How-do-I-configure-cron-for-DenyHosts-use)

[How can I disable hostname lookups?](https://github.com/denyhosts/denyhosts/wiki/How-can-I-disable-hostname-lookups)

[Will DenyHosts work with FreeBSD?](https://github.com/denyhosts/denyhosts/wiki/Will-DenyHosts-work-with-FreeBSD)

[Can I use a non-standard hosts.deny file?](https://github.com/denyhosts/denyhosts/wiki/Can-I-use-a-non-standard-hosts.deny-file)

[Can I use DenyHosts on FreeBSD using a non-standard hosts.deny file?](https://github.com/denyhosts/denyhosts/wiki/Can-I-use-DenyHosts-on-FreeBSD-using-a-non-standard-hosts.deny-file)

[Can DenyHosts purge old entries added to the HOSTS_DENY file?](https://github.com/denyhosts/denyhosts/wiki/Can-DenyHosts-purge-old-entries-added-to-the-HOSTS_DENY-file)

[What time values are appropriate for PURGE_DENY, DAEMON_SLEEP, DAEMON_PURGE?](https://github.com/denyhosts/denyhosts/wiki/What-time-values-are-appropriate-for-PURGE_DENY,-DAEMON_SLEEP,-DAEMON_PURGE)

[I just upgraded to 1.0.0, what do I need to do?](https://github.com/denyhosts/denyhosts/wiki/I-just-upgraded-to-1.0.0,-what-do-I-need-to-do)

[I just upgraded to 0.9.9 (or later) what do I need to do?](https://github.com/denyhosts/denyhosts/wiki/I-just-upgraded-to-0.9.9-(or-later)-what-do-I-need-to-do)

[DenyHosts is unable to parse my syslog (or other) log file](https://github.com/denyhosts/denyhosts/wiki/DenyHosts-is-unable-to-parse-my-syslog-(or-other)-log-file)

[Can I supply additional regular expressions to DenyHosts?](https://github.com/denyhosts/denyhosts/wiki/Can-I-supply-additional-regular-expressions-to-DenyHosts)

[What is the difference between FAILED_ENTRY_REGEX and USERDEF_FAILED_ENTRY_REGEX?](https://github.com/denyhosts/denyhosts/wiki/What-is-the-difference-between-FAILED_ENTRY_REGEX-and-USERDEF_FAILED_ENTRY_REGEX)

[Can I use DenyHosts with djb multilog?](https://github.com/denyhosts/denyhosts/wiki/Can-I-use-DenyHosts-with-djb-multilog)

Q. 2.16 	Why isn't DenyHosts recognizing successful ssh logins?

[What is the difference between DENY_THRESHOLD_INVALID, DENY_THRESHOLD_ROOT and DENY_THRESHOLD_VALID and DENY_THRESHOLD_RESTRICTED?](https://github.com/denyhosts/denyhosts/wiki/What-is-the-difference-between-DENY_THRESHOLD_INVALID,-DENY_THRESHOLD_ROOT-and-DENY_THRESHOLD_VALID-and-DENY_THRESHOLD_RESTRICTED)

[Can I specify a set of users that should never be able to login?](https://github.com/denyhosts/denyhosts/wiki/Can-I-specify-a-set-of-users-that-should-never-be-able-to-login)

Q. 2.19 	Can I specify an alternate timestamp format for the DAEMON_LOG file?

Q. 2.20 	Can failed login attempts be reset over a period of time?

Q. 2.21 	Can failed login attempts be reset automatically?

Q. 2.22 	Does DenyHosts support plugins?

Q. 2.23 	Can TCPWRAPPERS automatically invoke DenyHosts per login attempt?

Q. 2.24 	Can I dynamically specify configuration values?

Q. 2.25 	How can I rotate the DenyHosts logfile (/var/log/denyhosts)?


## Using DenyHosts

Q. 3.0 	I've configured DenyHosts, now what?

Q. 3.1 	Do I need to run DenyHosts as root?

Q. 3.2 	How should DenyHosts be run?

Q. 3.3 	When my logs are rotated will DenyHosts work properly?

Q. 3.4 	I want to process the entire log file regardless of the last offset, how can I do this?

Q. 3.5 	DenyHosts exits without producing any output, what happened?

Q. 3.6 	I don't want to receive an email report of hosts added to /etc/hosts.deny.

Q. 3.7 	How can I prevent a legitimate IP address from being blocked by DenyHosts?

Q. 3.8 	What if SSH sometimes logs hostnames rather than IP addresses, how can I prevent these from being blocked?

Q. 3.9 	DenyHosts reports suspicious login activity for allowed hosts, how can I stop this?

Q. 3.10 	Can DenyHosts process gzipped logfiles

Q. 3.11 	Can DenyHosts process bzipped (bz2) logfiles

Q. 3.12 	I've just upgraded to 0.8.0 (or greater) and want to update my HOSTS_DENY for use with PURGE_DENY

Q. 3.13 	How can I prevent more than one instance of DenyHosts from running?

Q. 3.14 	Why does DenyHosts report "Error sending email"?

Q. 3.15 	Can DenyHosts email reports to SMTP servers that require authentication?

Q. 3.16 	Can DenyHosts be run as a daemon (background) process?

Q. 3.17 	I have additional questions, where can I get help?

Q. 3.18 	I've found a bug, will you fix it?

Q. 3.19 	How can I remove an IP address that DenyHosts blocked?

Q. 3.20 	What are all of the files in my DenyHosts WORK_DIR?


## DenyHosts Synchronization Mode

Q. 4.0 	What is synchronization mode?

Q. 4.1 	What is denyhosts.net?

Q. 4.2 	How does synchronization mode work?

Q. 4.3 	What are the requirements for synchronization mode?

Q. 4.4 	Is synchronization mode enabled by default?

Q. 4.5 	How do I enable synchronization mode?

Q. 4.6 	How do I configure synchronization mode?

Q. 4.7 	Can I just send denied data?

Q. 4.8 	Can I just receive data?

Q. 4.9 	When receiving denied data will I get all denied hosts?

Q. 4.10 	How do I know that DenyHosts synchronization mode is working?

Q. 4.11 	I decided that I don't want to use synchronization mode, how do I disable it?

Q. 4.12 	How long will retrieved ip addresses remain in my HOSTS_DENY file?

Q. 4.13 	What is the cost of the synchronization service?

Q. 4.14 	What information is collected from me?

Q. 4.15 	How will information collected from me be used?

[What is the acceptable use policy of the data that denyhosts.net provides?](https://github.com/denyhosts/denyhosts/wiki/What-is-the-acceptable-use-policy-of-the-data-that-denyhosts-sync-server-provides)

[I administer many commercial servers, can I run my own denyhosts.net server?](https://github.com/denyhosts/denyhosts/wiki/I-administer-many-commercial-servers,-can-I-run-my-own-Denyhosts-Sync-Server)

## Building DenyHosts

[How do I Build DenyHosts For Linux?](https://github.com/denyhosts/denyhosts/wiki/Building-Denyhosts)