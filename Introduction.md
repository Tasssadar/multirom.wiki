MultiROM gives your device the ability to install and boot multiple Android ROMs, or even other Linux based operating systems alongside each other.

### Components

MultiROM is composed of three basic components that work together to make this possible:

* **TWRP Custom Recovery with MultiROM Extensions** - A specially modified TWRP recovery is used to install secondary Android ROMs and alternate operating systems, and keep the primary ROM from overwriting the others.
  * [Tasssadar is creating a new Android app](https://github.com/Tasssadar/MultiROMMgr) that could supplement the functions of this modified recovery, for greater convenience.
* **Custom Linux Kernel with `kexec-hardboot`** - A custom Linux kernel with `kexec-hardboot` must be installed to allow MultiROM to a new Linux kernel into memory. More information about kexec [can be found here.](http://en.wikipedia.org/wiki/Kexec)
* **MultiROM Bootloader** - After the Linux kernel is loaded, this bootloader pops up to prompt the user which operating system to run (Android, Ubuntu Touch, other Linux). You can also choose to boot to the custom recovery.

## Installation

To install MultiROM on your device, check the sidebar and see if your device is supported, and follow the instructions there..

Here is an outline of the basic procedure: (Some devices may differ)

1. **Unlock the bootloader.** The bootloader needs to be unlocked to install a custom kernel and recovery. Your device does not actually have to be rooted, but it definitely helps.
2. **Flash the modified TWRP custom recovery to your device.** - The standard procedure is to use `fastboot flash recovery`. Alternatively, you can use the [Flashify](https://play.google.com/store/apps/details?id=com.cgollner.flashify) app (requires root).
3. **Install a custom Linux kernel with `kexec-hardboot` support.** You can use any custom recovery to do so. Lists of such kernels are provided in the device instructions.
4. **Install the MultiROM Bootloader**. Just flash this zip file in the custom recovery to install it.

## Explanation of MultiROM Menus

### TWRP MultiROM Extensions

Main Menu

- **Add ROM** - add ROM to boot
- **List ROMs** - list installed ROMs and manage them
- **Inject boot.img file** - When you download for example kernel, which is distrubuted as whole boot.img (eg. franco kernel), you have to use this option on it, otherwise you would lose MultiROM.
- **Inject curr. boot sector** - Use this option if MultiROM does not show up on boot, for example after kernel installation.
- **Settings** - well, settings.

Manage ROM

- **Rename, delete** - I believe these are obvious
- **Flash ZIP** (only Android ROMs) - flash ZIP to the ROM, for example gapps
- **Add/replace boot.img** - replaces boot.img used by this ROM. Generally used by developers only.
- **Re-patch init** - this is available only for ubuntu. Use it when ubuntu cannot find root partition, ie. after apt-get upgrade which changed the init script.

### MultiROM Bootloader

(FIXME: add a list of bootloader functions)

## Using MultiROM

MultiROM is capable of installing:

* Android Primary ROMs (internal)
* Android Secondary ROMs
* Alternative Linux-based operating systems
* Ubuntu Touch
* ROMs on USB Drives (Supported devices only)

The instructions below are just general guides. Your device may differ, so check the device guides in the sidebar first.

### Install Primary ROM (Internal)

You can still update and install your primary Android ROM as usual, with just one added step:

1. Boot to TWRP recovery.
2. Flash ROM's ZIP file as usual. 
3. Run a factory reset if needed (it won't erase secondary ROMs).
4. Go to `Advanced -> MultiROM` in recovery and run `Inject curr. boot sector`.
  * (Editor's note: check if newer MultiROM versions do this automatically)

### Installing Android Secondary ROMs

All devices support installing secondary Android ROMs. You can install as many as you'd like, as long as there is enough space. Typical Android 4.2 installations need more than 700 MB.

1. Make sure you have enough space. 
2. Go to TWRP recovery, select `Advanced -> MultiROM -> Add ROM.` 
3. Select the ROM's zip file and confirm.
4. Your secondary ROM will be installed. Now reboot, and you can use the MultiROM bootloader to load your secondary ROM.

### Installing Alternative Operating Systems

> **Note:** Ubuntu Touch has its own unique installation method, found in the next section.

If your device supports alternative Linux-based operating systems, you can also install them using MultiROM. That way, you can switch back to Android whenever you need to.

(FIXME: needs instructions)

### Installing Ubuntu Touch

Ubuntu Touch requires 2.5 GB or at least 5% free space on your flash drive **after installation**. 

1. Download the file  `<version-name>-preinstalled-touch-armhf.zip` from [here.](http://cdimage.ubuntu.com/ubuntu-touch/daily-preinstalled/current/)
  * The `<version-name>` is something similar to `saucy` or `trusty`.
2. Download the file `<version-name>-preinstalled-touch-armel+<codename>.zip` from [here.](http://cdimage.ubuntu.com/ubuntu-touch/daily-preinstalled/current/)
  * The `<codename>` should match the one your for device. Our instructions in the sidebar will tell you what that codename is.
  * Make sure the version name is the same as the first file you downloaded. (something similar to `saucy` or `trusty`)
3. Put both ZIP files to your `/sdcard`.
4. Boot to to recovery, select `Advanced -> MultiROM -> Add ROM`.
5. Select **Ubuntu Touch** as ROM type, and proceed with installation.
6. If it is installed to USB drive, it takes quite a while to boot up, and it might even enter sleep mode before showing any real graphics, just wake it up using power button.

### Installing to a USB drive (Supported devices only)

During installation, recovery lets you select install location. Plug in the USB drive, wait a while and press "refresh" so that it shows partitions on the USB drive. You just select the location (extX, NTFS and FAT32 partitions are supported) and proceed with the installation.

If you wanna use other than default FAT32 partition, just format it in PC. If you don't know how/don't know where to find out how, you probably should not try installing MultiROM.

If you are installing to NTFS or FAT32 partition, recovery asks you to set image size for all the partitions - this cannot be easilly changed afterward, so choose carefully. FAT32 is limited to maximum of 4095MB per image - it is limitation of the filesystem, I can do nothing about that.

Installation to USB drives takes a bit longer, because the flash drive is (usually) slower and it needs to create the images, so installation of Ubuntu to 4Gb image on my pretty fast USB drive takes about 20 minutes. 

---

Enumerating USB drive can take a while in MultiROM menu, so when you press the "USB" button in MultiROM, wait a while (max. 30-45s) until it searches the USB drive. It does it by itself, no need to press something, just wait.

### Uninstalling MultiROM

You will need to flash an uninstaller zip file in your custom recovery to get rid of MultiROM. This can be found in your device's guide in the sidebar.

You could also reflash TWRP recovery with an ordinary custom recovery, but there's no need to, since TWRP will work normally without MultiROM.

## Development History

MultiROM was originally developed for two devices by Tasssadar, the LG Optimus One/P500/V, and the Google Nexus 7 (2012).  At first, Tasssadar held off on the difficult task of porting the innovative solution to other platforms. 

However, Oblikas took it into his own hands, creating unofficial ports for the Nexus 4, HTC One, and SGS4 GPE. Through that effort, MultiROM began to spread it's unique features, and we hope that someday, it could even be as ubiquitous as the custom recovery. 

But of course, we will need your help. Developer documentation for port developers can be found in the sidebar.