Booting the installer can be bothersome. Usually all you need is the Netboot installer. The only thing we need to do is to load the installer's kernel and initrd or the mini.iso for external media!!!

You can replace the qemu-system-x86_64 command with kvm if this is supported on your system!

## Required files

Just download the [netboot files](https://d-i.debian.org/daily-images/amd64/daily/netboot/debian-installer/amd64/) of the installer.

You'll need the kernel and the initrd files:

* [linux](https://d-i.debian.org/daily-images/amd64/daily/netboot/debian-installer/amd64/linux)
* [initrd](https://d-i.debian.org/daily-images/amd64/daily/netboot/debian-installer/amd64/initrd.gz)

I'm downloading them to the /boot/installer directory on my system. But it can be any location on your system.

## Boot with qemu

Just run qemu with the files:
```
qemu-system-x86_64 -m 2048 -kernel /boot/installer/linux -initrd /boot/installer/initrd.gz
```
That's it. You'll be presented with the text-based installer

If you want it directly in the terminal instead of its own window:
```
qemu-system-x86_64 -m 2048 -kernel /boot/installer/linux -initrd /boot/installer/initrd.gz -nographic -append "console=ttyS0"
```
*Note that the Qemu example doesn't add an image for a harddrive. Qemu is just used for testing here. Lookup qemu docs to add a hd image and a shitload of other options for better performance.*

## From grub

You probably use grub to boot your own OS on your system. At least on Debian based systems you can add a custom menu entry by adding the following text to /etc/grub.d/40_custom:
```
menuentry "Debian Netboot installer" {
        insmod ext2
        set root='(hd0,4)'
        linux /boot/installer/linux
        initrd /boot/installer/initrd.gz
}
```

Notes:

* menuentry: This entry will be displayed on the GRUB2 boot menu. You can name it whatever you like.
* The insmod command inserts a module. In this case we insert the ext2 module as the files as stored on a ext based filesystem. Other filesystems are also possible. Lookup the grub docs.
* The set command sets the fourth partition of my first hard drive as the root directory. 
* The linux command loads a Linux kernel from the specified path. 
* The initrd command loads an initial ramdisk from the specified path. It can only be used after the linux command has been run. The initial ramdisk is a minimal root file system loaded in RAM and mounted.

## External media using the mini.iso

First download the [mini.iso](https://d-i.debian.org/daily-images/amd64/daily/netboot/mini.iso).

### Mini.iso from qemu

```
qemu-system-x86_64 -m 2048 -cdrom mini.iso
```

# Boot from external media

I assume you know how to boot the system from external media (USB drive, SD card, etc)

Just write the mini.iso file to the external media drive as root!

```
dd if=mini.iso bs=1M of=/dev/yourdevice status=progress conv=fsync
```
The `status=progress conv=fsync` is optional!
 
When finished just boot the system from the drive

# Qemu with a HD image

Create an image:

```
 qemu-img create -f qcow2 install.img 2048M
```

append `-hda install.img` to the qemu command line options