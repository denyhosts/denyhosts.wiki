New to version 0.9.9 (and greater), DenyHosts allows the end-user to supply custom regular expressions that may be necessary to parse unusual *SECURE_LOG* files. This feature requires knowledge of regular expressions. If you are unsure how to parse your particular log file please feel free to open a GitHub Issue for regex support.

The following regex entries can be overridden in your denyhosts.conf file:

-   SSHD_FORMAT_REGEX
-   FAILED_ENTRY_REGEX
-   FAILED_ENTRY_REGEX2
-   FAILED_ENTRY_REGEX3
-   FAILED_ENTRY_REGEX4
-   FAILED_ENTRY_REGEX5
-   FAILED_ENTRY_REGEX6
-   SUCCESSFUL_ENTRY_REGEX

Note that each of these configuration parameters are completely optional. If a value is not configured within this file then the default value will be used. The defaults can be seen by viewing the DenyHosts/regex.py file within the source distribution.

When providing a custom regular expression make sure that you only include the portions between the opening and closing triple-quotes (ie. '''**this value**'''). That is if you are modifying the SSHD_FORMAT_REGEX which appears in DenyHosts/regex.py as:

*SSHD_FORMAT_REGEX = re.compile(r""".\* (sshd.\*:|\\[sshd\\]) (?P\<*message\>*.\*)""")*

You would enter the following in your denyhosts.cfg file:

*SSHD_FORMAT_REGEX = .\* (sshd.\*:|\\[sshd\\]) (?P\<*message\>*.\*)*

You could then customize the above regex as you see fit based on your log file's particular format. You can use a tool such as [REGEX101](http://regex101.com) to test your custom regex patterns against your log contents.