MultiROM gives your device the ability to install and boot multiple Android ROMs, or even other Linux based operating systems alongside each other.

### Components

MultiROM is composed of three basic components that work together to make this possible:

* **Custom Linux Kernel with `kexec-hardboot`** - A custom Linux kernel with `kexec-hardboot` must be installed to allow MultiROM to a new Linux kernel into memory. More information about kexec [can be found here.](http://en.wikipedia.org/wiki/Kexec)
* **TWRP Custom Recovery with MultiROM Extensions** - A specially modified TWRP recovery is used to install secondary Android ROMs and alternate operating systems.
  * There is a possibility that 
* **MultiROM Bootloader** - After the Linux kernel is loaded, this bootloader pops up to prompt the user which operating system to run (Android, Ubuntu Touch, other Linux). You can also choose to boot to the custom recovery.

## Development History

MultiROM was originally developed for two devices by Tasssadar, the LG Optimus One/P500/V, and the Google Nexus 7 (2012).  At first, Tasssadar held off on the difficult task of porting the innovative solution to other platforms. 

However, Oblikas took it into his own hands, creating unofficial ports for the Nexus 4, HTC One, and SGS4 GPE. Through that effort, MultiROM began to spread it's unique features, and we hope that someday, it could even be as ubiquitous as the custom recovery. 

But of course, we will need your help. Developer documentation for port developers can be found in the sidebar.