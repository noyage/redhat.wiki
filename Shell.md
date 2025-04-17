<h3>What is the Shell?</h3>

* the interface between the user and the kernel
* when a user logs in, `/usr/bin/login` program checks the username and password and then launches whatever shell defined in the user's `/etc/passwd` entry
* the shell is a Command Line Interpreter (CLI)
  * it interprets the commands the user types in and arranges for them to be carried out
  * the commands a user types in are actually compiled programs (mostly), some are shell _built-ins_
  * most users today use the BASH shell but there are others:
    * Bourne shell (sh, written by Stephen Bourne at Bell Labs)
    * Z-shell (zsh)
    * C-shell (csh)
    * Korn shell (ksh)
    * Bash shell (Bourne Again SHell)