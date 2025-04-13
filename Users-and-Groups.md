<h2>Overview</h2>
* everything in Unix is a file
* every file belongs to one or more group
* every file has a user
* use `ls` or `stat` command to list user/group info:

```
$ ls -l 20250412_145304.jpg
-rw-rw-r-- 1 ra359 ra359 980806 Apr 12 14:54 20250412_145304.jpg

$ stat 20250412_145304.jpg
  File: 20250412_145304.jpg
  Size: 980806    	Blocks: 1920       IO Block: 4096   regular file
Device: 259,4	Inode: 19670268    Links: 1
Access: (0664/-rw-rw-r--)  Uid: ( 1000/   ra359)   Gid: ( 1000/   ra359)
Access: 2025-04-12 14:54:55.409909937 -0400
Modify: 2025-04-12 14:54:37.053411996 -0400
Change: 2025-04-12 14:54:37.053411996 -0400
 Birth: 2025-04-12 14:54:37.018411046 -0400
```


<h2>Manually create user</h2>
<h3>