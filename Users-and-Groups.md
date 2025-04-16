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


<h3>Available shells</h3>

* `$ cat /etc/shells`

<h3>Delete user</h3>

* `# usedel (username)`

<h3>Modify user</h3>

* old school way (risky): `# vipw`
* change shell
  * `$ usermod --shell /bin/bash (username)`
  * `$ chsh --shell /bin/ksh (username)`

<h3> chage command </h3>
* Set and alter password aging parameters among users

<h3> /etc/passwd file </h3>

* user1:x:1000:1000:RegularUser:/home/user1:/bin/bash
  
* username : encrypted password : uid : gid : GECOS : home directory : type of shell

<h3> Shadow file </h3>

* user passwords are encrypted

* user : encrypted password : lastchg days : min days : max days : warn days : inactive days: disabled days : not used 

<h3> gshadow file </h3>

* Provides an added layer of protection on the group level. Group passwords can be encrypted and stored in /etc/gshadow
* only readable as root
       *  user1 : encrypted password : groupadmins : members

