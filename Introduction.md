MultiROM gives your device the ability to install and boot multiple Android ROMs, or even other Linux based operating systems alongside each other.

MultiROM is composed of three basic components:

* **Custom Linux Kernel with `kexec-hardboot`** - A custom Linux kernel with `kexec-hardboot` must be installed to allow MultiROM to a new Linux kernel into memory. More information about kexec [can be found here.](http://en.wikipedia.org/wiki/Kexec)
* **TWRP Custom Recovery with MultiROM Extensions** - A specially modified TWRP recovery is used to install secondary Android ROMs and alternate operating systems. 
* **MultiROM Bootloader** - After the Linux kernel is loaded, this bootloader pops up to prompt the user which operating system to run (Android, Ubuntu Touch, other Linux). You can also choose to boot to the custom recovery.