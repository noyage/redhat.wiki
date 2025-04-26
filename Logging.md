syslog (System Logs)

## Logins
* `$ who` shows users currently logged in
* `$ whoami` who am i?
* `$id` info about you (or other users)
  * `$id (username)`
* `$ last` shows users who logged into this host
* `$ lastb` shows failed logins

### Login logs
* `sshd` logs to `/var/log/secure`
* keep in mind log rotation

## Managing Logs
* `/etc/logrotate.conf`
* `/etc/logrotate.d`

### /var directory

wtmp file
encrypted
must use last command to read wtmp file.

lastb
 shows failed login attempts
- also shown on /var/log/secure

