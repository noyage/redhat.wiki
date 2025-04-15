<h3>List Users</h3>

* `$ cat /etc/passwd` note this is a world-readable file
  * the format of the passwd file is based on the [GECOS format](https://en.wikipedia.org/wiki/Gecos_field)
  * username : x : UID : GID : comment : home directory : shell
* `$ cat /etc/shadow` only accessible to the `root` user

<h3>Create user</h3>

* make group first
  * `# groupadd (groupname)`  <-- takes next available GID
  * `# groupadd -g GID (groupname)`  <-- to specify GID number
*`# useradd -c "comment field" -d /home/username -s /bin/bash -u UID -g GID -m username`

<h3>Delete user</h3>

* `# usedel (username)`

<h3>Modify user's shell</h3>

* change shell: `$ usermod --shell /bin/bash (username)`
* you can also: `$ chsh --shell /bin/ksj (username)`