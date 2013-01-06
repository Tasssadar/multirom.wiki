**This page assumes that you've read [[Storing ROMs]] and [[Booting Linux based ROMs using kexec]].**  

### Configuration file
Since v5, MultiROM should be able to boot any Linux ROM without changing anything in the code. This is done using configuration file `rom_info.txt` in ROM's folder. There is an [example file in the repository](https://github.com/Tasssadar/multirom/blob/nexus7/rom_info.txt) - this file is configured to boot Ubuntu and contains comments about each of the options. You should be albe to understand the file by reading the comments.

### Creating ROM's folder
Create new ROM folder (see [[Storing ROMs]] to know where) and put the `rom_info.txt` file with proper configuration in there. You usually also want to put root folder or image there. That is all.

### Creating installation for ROM
This is actually a problem. I use [modified recovery](https://github.com/Tasssadar/Team-Win-Recovery-Project) to install Android and Ubuntu. You could just add your ROM and send a pull request, but I guess that you probably don't want to edit that code.  
You could use flashable ZIP files. They just have to create new ROM folder and put `rom_info.txt` and root in there.
Or, finally, you can just `adb push` all the files.

#### Using ZIP file
You can create installation ZIP file using template in [/ref_install_zip](https://github.com/Tasssadar/multirom/tree/nexus7/ref_install_zip).  
Size of the root.tar.gz is limited by free RAM, as it is extracted into /tmp, usually max ~850MB.
Make sure correct file permissions are stored in root.tar.gz, the command to compress root should be similiar to this:

    cd root
    sudo tar --numeric-owner -zpcf root.tar.gz ./*

