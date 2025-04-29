## Logical Volume Manager

### Components of LVM
* PV - Physical Volumes (disk devices)
* VG - Volume Groups (typically use just one VG)
* LV - Logical Volumes (one LV for each filesystem)

### Some commands

* check available space
  * `# vgs`
* list physical devices available to LVM
  * `# pvdisplay`
* list volume groups
  * `# vgdisplay`
* list logical volumes
  * `# lvdisplay`

