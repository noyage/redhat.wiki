## Logical Volume Manager

### Components of LVM
* Physical Volumes (PV) - disk devices
* Volume Groups (VG) - typically use just one VG
* Logical Volumes (LV) - one LV for each filesystem

### Some commands

* check available space
  * `# vgs`
* list physical devices available to LVM
  * `# pvdisplay`
* list volume groups
  * `# vgdisplay`
* list logical volumes
  * `# lvdisplay`

