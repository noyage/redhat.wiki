<h3>Brief History of GNU/Linux</h3>

* 1984: Richard Stallman starts GNU (GNU's Not Unix) project - create a free Unix, did not have a kernel
* 1991: Linus Torvalds creates kernel called Linux
* Linux + GNU = GNU/Linux (sadly usually just called Linux)
* 1993: Red Hat Inc. founded
* 1994: Red Hat Linux 1.0 released Nov 1994

<h3>Supported Hardware Platforms</h3>

* AMD/Intel 64-bit
* ARM 64-bit
* IBM Power Systems (Little Endian)
* IBM Z-architectures

<h3>Installation</h3>

* download ISO file
* create a bootable USB flash drive - use `dd` to write iso to flash drive:
  * use `lsblk` to verify which disk you will writing the ISO to
  * `dd if=file.iso of=/dev/sdX bs=1M conv=fdatasync,notrunc`

<h3>UEFI Secure Boot</h3>

* UEFI Secure Boot requires that the operating system kernel is signed with a recognized private key, which the system’s firmware verifies using the corresponding public key.
*  For Red Hat Enterprise Linux Beta releases, the kernel is signed with a Red Hat Beta-specific public key, which the system fails to recognize by default.
* If you plan to install a Beta release of Red Hat Enterprise Linux, on systems having UEFI Secure Boot enabled, then first disable the UEFI Secure Boot option and then begin the installation.

<h3>Hardware Requirements</h3>
* check [Red Hat Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/interactively_installing_rhel_from_installation_media/index#preparing-the-rhel-installation)
