Thanks to Canonical's research on [Ubuntu Desktop on Nexus devices](), the Nexus 7 (2012) has very good support for full featured Desktop Linux, rather than just Android. The Nexus 7 is also capable of using a USB keyboard and mouse using a USB Host adapter, without the need for an external power supply.

Unfortunately, Ubuntu Desktop was discontinued after the rollout of Ubuntu Phone, and was never extended past the Nexus 7 (2012) with Tegra 3 processor.

Currently, the only distro that is set up to work out of the box is Mer + KDE Plasma Active. Arch Linux ARM is also well supported, though it requires more manual configuration than the typical distro (but a detailed manual is included). 

Ubuntu Desktop requires quite a bit of extra hacking to make it usable again, and 13.04 is no longer supported, making the task a bit harder.

## Supported Linux Distros

* **KDE Plasma Active + Mer**
  * [Download (Plasma Active 4.0 [20140121])](http://goo.im/devs/Tassadar/plasma/plasma_grouper_20140121.mrom) - More stable than old version.
  * [Download (Plasma Active 3.0 [20130406])](https://docs.google.com/file/d/0B9ZvdqAbuJi2blQ0TDgweFFKTlU/edit)
    * *Username/Password:* `mer/mer`, `root/mer`
  * [Wiki](https://wiki.merproject.org/wiki/Community_Workspace/Tegra3/Nexus7)
  * [Known Issues](https://wiki.merproject.org/wiki/Community_Workspace/Tegra3/Nexus7/PA_Known_Issues)
  * [Tegra3 rootfs images](http://os.archlinuxarm.org/os/tegra/)
* **Arch Linux ARM** (Follow the directions in the manual, then check the Arch Linux Wiki for deeper mods)
  * [Manual](https://docs.google.com/document/d/1G9vF5v2TN2c6ocyb_hmD1ve7OK4GdCP84rfaXgiLmB4/edit)
  * [Arch Linux Wiki](http://wiki.archlinux.org)
* **Ubuntu Touch** - Use the [MultiROM Manager App](https://play.google.com/store/apps/details?id=com.tassadar.multirommgr&hl=en) to install it.

### Discontinued

* **Ubuntu Desktop** (Discontinued after 13.04)
  * *Installation Steps:* Download Ubuntu 13.04 image linked below. Put the image in the memory of N7 or to USB flash drive and go to recovery. Select `Advanced -> MultiROM -> Add ROM` and choose **Ubuntu** as ROM type. Then select the Ubuntu's image and confirm. Clean installation of Ubuntu is 1.5gb big, and takes a while (10 minutes?) to install.
  * [Tegra3 rootfs image (13.04)](http://cdimage.ubuntu.com/releases/13.04/release/ubuntu-13.04-preinstalled-desktop-armhf+nexus7.img.gz)
  * [Wiki](https://wiki.ubuntu.com/Nexus7)
    * [Usage](https://wiki.ubuntu.com/Nexus7/UsingTheDevice)
    * [FAQ](https://wiki.ubuntu.com/Nexus7/FAQ)
* **Bodhi Linux** (Discontinued)
  * [Download](https://docs.google.com/open?id=0B_0YEp-TlF2jZUZWd040R0NTTzA)
    * *Username/Password:* `armhf`/`bodhilinux`
  * [Known Issues](http://forums.bodhilinux.com/index.php?/forum/40-nexus-7/)
  * [Tegra3 rootfs images](http://sourceforge.net/projects/bodhilinux/files/ARMHF/Nexus7/)

### Under Development

* **WebOS Alpha** (needs development)
  * [Download (20130122)](http://www.mediafire.com/?3m58uuvysxiwypw)
  * [WebOS MultiROM Packer](https://github.com/Tasssadar/webos_multirom_packer)
  * [Tegra3 rootfs images](http://build.webos-ports.org/webos-ports/images/grouper/)

## Ubuntu Desktop

[YouTube Video](https://www.youtube.com/watch?v=2iAoerwDWgI)

For more information, see the [Ubuntu Desktop Nexus 7 Manual](https://wiki.ubuntu.com/Nexus7).

The Unity Desktop Environment is very buggy, slow, and just not a good fit on the Nexus 7. If you want to use Ubuntu on the Nexus 7, it is strongly recommended to replace Unity with KDE or LXDE.

### Keyboard with USB Host

A USB keyboard is not required, but can be extremely helpful. Buy a USB OTG cable (not just any random microUSB to USB adapter), and the keyboard will work out of the box; no need for a powered USB hub.

A mouse can also be plugged in using a USB hub, but the keyboard is the most important 

### Installing KDE

Surprisingly, [Desktop KDE works much better than Unity.](https://www.youtube.com/watch?v=OUD7VeL90e4) The text and UI elements can even be [resized to a more comfortable size.](https://www.youtube.com/watch?v=3lyGiRQfCic)

Alternatively, KDE Plasma Active, a new interface built specifically for tablets, can also be installed.

First, make sure you have a WiFi connection activated.

Open a Terminal by pressing the 4-square icon at the top-right, clicking **Show Onboard** to open the soft keyboard, and tap the keyboard combination `Ctrl-Alt-T`.

To install, type this command to install a minimal version of KDE, and press Enter:

    sudo apt-get install kde-plasma-desktop kubuntu-default-settings kde-config-gtk-style gtk3-engines-oxygen

If you want everything included in the typical Kubuntu distro (such as Libreoffice), use this command and press Enter:

    sudo apt-get install kubuntu-desktop

Don't forget to type `y` and Enter again to confirm installation.

Eventually, halfway through the installation, the program will ask you whether you want to change display managers. It is recommended that you stick with Lightdm, so that the onscreen keyboard remains the same.

Next, configure Lightdm to start KDE by default instead of Unity:

    sudo /usr/lib/lightdm/lightdm-set-defaults -s kde-plasma

Finally, log out (rather than restarting or turning off), tap the Ubuntu icon next to the user name, and choose **KDE Plasma Workspaces**. Then type in your password and log in. If you need an onscreen keyboard to type, tap the Accessibility Icon (a spread eagled man in a circle), and click **Show Onboard**.

KDE will now be started. However, it probably needs to be configured for optimal performance.

* [Source: WikiHow - Open a Terminal Window in Ubuntu](http://www.wikihow.com/Open-a-Terminal-Window-in-Ubuntu)
* [Source: Ubuntu Wiki - Installing KDE on Ubuntu](https://help.ubuntu.com/community/InstallingKDE)

### Configuring KDE for the Nexus 7

(needs work)

KDE needs a little more configuration on the Nexus 7 for optimal performance.

Here are a few issues that exist on 13.04 (according to Muktware, KDE ran perfectly in 12.10, so try that out). The fixes do exist and shouldn't be too hard, but people haven't made them yet.

* Panel, Font, Icon Resizing - Can be easily resized, so that they are large enough to click and drag with a finger. Go to System Settings and experiment with the config that works for you.
* Autorotate
* Onscreen Keyboard - needs fixing
  * Go to the KDE Menu, System Settings, under System Administration click Startup and Shutdown, click the Add Program button, find Onboard under Utilities, and add it to start it up every time.
* NetworkManager and Bluetooth - These need to be reconfigured.
* Touchscreen issues - For some reason, sometimes the touchscreen is unable to click on the panel or desktop, even though the mouse works fine.

### Removing Unity

### Installing KDE Plasma Active/Kubuntu Active

[YouTube Video](https://www.youtube.com/watch?v=Bb7isMAmwW0)

KDE Plasma Active is a special version of KDE specifically designed to be run on mobile devices, and has a far better suited multitasking Activities methodology, just like the Nokia N900, Palm Pre, or Android. 

Now, Plasma Active can be installed as part of the experimental Kubuntu Active distro on Ubuntu 13.04 Desktop.

    sudo apt-get install kubuntu-active

Unfortunately, mouse and touchscreen support doesn't work well during testing, so use the Mer variant of Plasma Active instead of on Ubuntu.

## Recommended Fixes

### KDE Plasma Active + Mer

> Credits to [lintz](http://forum.xda-developers.com/showpost.php?p=36573081&postcount=4) for the instructions

Recomended "fixes" after first install (Mer, Plasma ndr) :

Install custom keyboard (write this comands in terminal start with su and after the password for root by default mer)

    zypper ar -G http://repo.pub.meego.com/home:/wonk...k:Testing.repo
    zypper up maliit-active libmaliit-quick
    killall -9 maliit-server

Update the system (use su and root password first)

    zypper ref && zypper up

Install GUI package manager (same here su and root password)

    zypper in apper

## Creating Your Own `.mrom` Image

* [XDA-Developers - Old Instructions (kept for reference)](http://forum.xda-developers.com/showpost.php?p=36573066&postcount=3)
* [Booting Linux based ROMs using kexec](https://github.com/Tasssadar/multirom/wiki/Booting-Linux-based-ROMs-using-kexec)
* [ZIP Template for MultiROM on Nexus 7](https://github.com/Tasssadar/multirom/tree/nexus7/installer)
* [Ubuntu Desktop for Nexus 7 Wiki - Developing/Hacking](https://wiki.ubuntu.com/Nexus7/Developers)

## Sources

* [XDA-Developers - MultiROM for Nexus 7](http://forum.xda-developers.com/showthread.php?t=2011403)
* [XDA-Developers - Linux Desktop ROM Installers](http://forum.xda-developers.com/showthread.php?t=2093797)
* [XDA-Developers - Releasing the Arch Linux Manual for Nexus 7](http://forum.xda-developers.com/showthread.php?t=2368304)