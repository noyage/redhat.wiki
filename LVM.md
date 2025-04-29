## Logical Volume Manager

### Components of LVM
* PV - Physical volumes (disk devices)
* VG - Volume groups (typically use just one VG)
* LV - Logical volumes (one LV for each filesystem)

### Some commands

* check available space
  * `# vgs`
* list physical devices available to LVM
  * `# pvdisplay`
* list volume groups
  * `# vgdisplay`
* list logical volumes
  * `# lvdisplay`

