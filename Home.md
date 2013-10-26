> This wiki will one day replace the official forum instructions on XDA with cleaner and community editable guides.

MultiROM is one-of-a-kind multi-boot mod, working on certain Android devices. It can boot any Android ROM as well as other systems such as Ubuntu Touch, Linux, and WebOS. The main part of MultiROM is a boot manager, which appears every time your device starts and lets you choose ROM to boot.

See MultiROM in action in [this YouTube video.](https://www.youtube.com/watch?v=JDnDNxqfSaw)

For more information, read the [[Introduction]].

---

To install MultiROM, check out the installation guide for your device below in the sidebar. You can also find supplementary information about the workings of MultiROM for developers.

#### Features

* Multiboot any number of Android ROMs
* Restore nandroid backup as secondary ROM
* Use for example Ubuntu Touch or Desktop alongside with Android, without the need of device formatting
* Boot from USB drive attached via OTG cable

#### WARNING

This whole thing is basically one giant hack - none of these systems are made with multibooting in mind. While MultiROM no longer messes with the data partition or boot sector, it is possible that something goes wrong and you will have to flash factory images again. 

Make backups. Always.

### User Guides

<!-- EDITOR'S NOTE
The wikipage for each device must be named after it's codename, to reduce confusion. For example:

* [[Name of Device|Codename]]

Only the **Name of Device** will be displayed as link text. It will link to the page **Codename**.
-->

To install MultiROM on your device, or for more information about specific implementation on that device, click a link below:

* [[Google Nexus 7 (2013) [flo]|Flo]]
* [[Google Nexus 4 [mako]|Mako]]
* [[Google Nexus 7 (2012) [grouper]|Grouper]]

## Developer Notes

Notes on how MultiROM actually works.

* [[Storing ROMs]] - Explains how MultiROM stores ROMs.
* [[Booting Linux based ROMs using kexec]] - How MultiROM boots linux-based ROMs using kexec (eg. Ubuntu)
* [[Add support for new ROM type]] - How to make your ROM (as in port of some linux OS) working with MultiROM
* [[run on boot scripts]] - MultiROM can run bash scripts before ROM is booted (for advanced users)
* [[MultiROM Logs]] - How MultiROM logs work and how to find them to see what went wrong.