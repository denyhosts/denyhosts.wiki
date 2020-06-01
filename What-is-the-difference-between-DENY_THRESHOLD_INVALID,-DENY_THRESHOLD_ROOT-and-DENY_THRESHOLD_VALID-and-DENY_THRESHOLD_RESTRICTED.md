*DENY_THRESHOLD_INVALID* - applies to non-existent (aka invalid accounts that do not appear in /etc/passwd) user accounts

*DENY_THRESHOLD_ROOT* - applies to login attempts to the *root* user account

*DENY_THRESHOLD_VALID* - applies to existent user accounts (those that exist within /etc/passwd)

*DENY_THRESHOLD_RESTRICTED* - (New in v2.1) Applies to the optionally defined usernames in WORK_DIR/restricted-usernames. See [restricted users](https://github.com/denyhosts/denyhosts/wiki/Can-I-specify-a-set-of-users-that-should-never-be-able-to-login) for more details.

Typically, the value for *DENY_THRESHOLD_VALID* should be larger than the *DENY_THRESHOLD_INVALID* value and the value for *DENY_THRESHOLD_ROOT* should be less than *DENY_THRESHOLD_INVALID*. That is:
 *DENY_THRESHOLD_ROOT \< DENY_THRESHOLD_INVALID \< DENY_THRESHOLD_VALID*

*DENY_THRESHOLD_RESTRICTED* should typically be the same as *DENY_THRESHOLD_ROOT*.

As an example, consider a system "myhost" that has a valid user "foo" and an invalid user "bar" (that is, "foo" exists in the /etc/passwd file on "myhost", whereas "bar" does not). If a user at host 1.1.1.1 attempts to login to "foo@myhost" more than *DENY_THRESHOLD_VALID* then 1.1.1.1 will be blocked (added to the *HOSTS_DENY* file). However, if a user at 2.2.2.2 had attempted to login to "bar@myhost" then that IP address would be blocked after *DENY_THRESHOLD_INVALID* attempts. If a user at 3.3.3.3 attempted to login to multiple accounts ("foo" and "bar") then the IP address would be blocked as soon as either threshold was exceeded.

Therefore, at most, a malicious user can attempt to gain access to your system *DENY_THRESHOLD_INVALID* + *DENY_THRESHOLD_VALID* times before being added to *HOSTS_DENY*.