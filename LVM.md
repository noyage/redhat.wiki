## Logical Volume Manager
* LVM is used to manage disk storage
* allows filesystems to be resized, span across multiple physical disks, use random disk space, etc.

### Components of LVM
* Physical Volumes (PV) - disk devices
* Volume Groups (VG) - typically use just one VG
* Logical Volumes (LV) - one LV for each filesystem

### LVM commands

* check available space
  * `# vgs`
* list physical devices available to LVM
  * `# pvdisplay`
* list volume groups
  * `# vgdisplay`
* list logical volumes
  * `# lvdisplay`


### Grow EXT4 filesystem
```
# lvextend -L +8G /dev/mapper/xyz
# resize2fs /dev/mapper/xyz
```

### Grow XFS filesystem
```
# lvextend -L +8G /dev/mapper/xyz
# xfs_growfs /dev/mapper/xyz
```
