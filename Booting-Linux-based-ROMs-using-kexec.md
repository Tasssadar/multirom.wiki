**Host kernel:** the one which boots another kernel, the one which usually is in boot.img  
**Guest kernel:** the one which we are  kexec-ing into
## Requirements
* Both host and guest kernels must be patched with kexec-hardboot patches. The host kernel requires [full patch](https://github.com/Tasssadar/android_kernel_asus_grouper/commit/ef06f6d14009f5b0f0d3ab552a6aacfef79a4528), the guest kernel requires only [two compatibility patches](https://gist.github.com/4458581). The guest patchs [is already merged](https://lists.ubuntu.com/archives/kernel-team/2012-November/023076.html) into Ubuntu's Nexus 7 kernel, so if you use that, you are okay.
* ROM's init script must be able to mount either folder or image as root. The path is passed as cmdline parameter (which also means that there must be no spaces in ROM's name, because most init scripts can't handle that).

## What MultiROM does
It just loads ROM's kernel and initrd using kexec and sets correct cmdline. It then reboots into ROMs kernel and lets it handle it's own stuff. It does basically the same thing as if you issued following fastboot command:

    fastboot -c "*cmdline with root's path*" boot vmlinuz initrd.img

As you can see, it does it really simply, thanks to kexec-hardboot.