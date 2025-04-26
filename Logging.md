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

### wtmp
* Succesful logins stored in `/var/log/wtmp` (stored as a binary file)
* Failed logins stored in `/var/log/btmp`
* `$ last`
* `$ lastb`

lastb
 shows failed login attempts
- also shown on /var/log/secure

