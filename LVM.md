## Logical Volume Manager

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


### Grow a filesystem under LVM control
```
# lvextend -L +8G /dev/mapper/xyz
# resize2fs /dev/mapper/xyz
```

