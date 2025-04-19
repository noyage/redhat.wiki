<h2>RHCSA (RHEL7)</h2>
<h3>Understand and Use Essential Tools</h3>

1. Access a shell prompt and issue commands with correct syntax (chapter 2)
2. Use input-output redirection (>, >>, | , 2>, etc) (chapter 4)
3. Use grep and regular expressions to analyze text (chapter 4)
4. Access remote systems using ssh (chapter 13)
5. Log in and switch users in multiuser targets (chapter 8)
6. Archive, compress, unpack, and uncompress files using tar, star, gzip, and bzip2 (chapter 2)
7. Create and edit text files (chapter 2)
8. Create, delete, copy, and move files and directories (chapter 3)
9. Create hard and soft links (chapter 3)
10. List, set, and change standard ugo/rwx permissions (chapter 3)
11. Locate, read, and use system documentation including man, info, and files in /usr/share/doc (chapter 2)

***

<h3>The UNIX filesystem</h3>

* What is the executable bit on a file used for?
* What is the executable bit on a directory used for?
* What does "recursive" mean?
  * `chmod -R 644 (directory)`
* Why is `chmod 777 (filename)` dangerous?
* When would you use Extended file ACL's (Access Control Lists)
  * When you need more granularity than User/Group/Other
  * for example, you want to allow everyone in a group plus one other UID
  * `/usr/bin/getfacl` and `/usr/bin/setfacl`
* What is a symbolic link?
* How do you delete a symbolic link?
* What is a hard link?
* How can you tell if a file has a hard link?
* Why bother having disk partitions?
* What is the difference between `/home/mike` and `home/mike` ?
  * full path vs relative path
* What is the difference between `./` and `../` ?
  * current directory vs parent directory
* What does tilde `~` represent?
* Given


```
$ ls -l /etc/passwd
-rw-r--r--. 1 root root 938 Apr 12 18:39 /etc/passwd
```

* what does 938 represent?
* If you did `chmod 600 (file)`, what would the permissions be for this file?
* What does the sticky bit do on a file?
* What does the sticky bit do on a directory?

<h3>The UNIX Shell</h3>

* How can you tell what shells are available on a system?
  * `$ cat /etc/shells`
* Why is the environmental variable `$PATH` important?
* Where is `$PATH` set?
  * `/etc/profile`
  * `~/.bashrc`
  * `~/.bash_profile`

<h3>Users/Groups</h3>

* Why would an account not have a shell?
* How can a user reset password?
* How can someone with root access reset a user's password?
* What is `/usr/sbin/vipw`?
* How can you tell who is logged into a system?
  * `/usr/bin/who`
  * `/usr/bin/last`
  * `/usr/bin/lastb`
* Logins via `ssh` are logged in `/var/log/secure`

<h3>Networks</h3>

* Be able to disable DHCP and manually configure hostname, static IP address, gateway, netmask
* What are the private (non-routable IP networks)?
* What happens if you don't have a default gateway?
* How can you test that your default gateway is working?

<h3>Secure Shell</h3>

* ssh replaced the old "r" commands:
  * `ssh` replaces unencrypted remote access `telnet`, `rsh`, `rlogin`
  * `scp` replaces unencrypted file transfer `rcp`
* Be able to disable password authentication and force users to use ssh keys
* What's the difference between `scp` and `sftp`?
  * https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol

<h3>What OS am I using?</h3>

* `$ cat /etc/os-release` works on any linux system
* `$ cat /etc/redhat-release` works on RedHat systems

