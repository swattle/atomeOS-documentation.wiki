# Appendix A. Installation Howto

## A.1. Booting the installer

The easiest way is probably to download the (CDROM) image because the files most people need are there on the image.

The subsections below will give the details about which image(s) you should get for each possible means of installation.

### A.1.1. Booting from CDROM

First of all download, the image for your architecture and burn it to a CD/DVD.

To boot the CD, you may need to change your BIOS configuration.

### A.1.2. USB memory stick

It's also possible to install from removable USB storage devices. For example, a USB keychain can make a handy _atomeOS_ install medium that you can take with you anywhere.

The easiest way to prepare your USB memory stick is to download an _atomeOS_ CD or DVD image that will fit on it and write the CD image directly to the memory stick. Of course, this will destroy anything already on the memory stick. This works because _atomeOS_ CD images are "isohybrid" images that can boot both from CD and from USB drives.

There are other, more flexible ways to set up a memory stick to use the _atomeOS_ installer.

Some BIOSes can boot USB storage directly, and some cannot. You may need to configure your BIOS to boot from a “removable drive” or even a “USB-ZIP” to get it to boot from the USB device.

### A.1.3. Booting from network

It's also possible to boot the _atomeOS_ installer completely from the net. The various methods to netboot depend on your architecture and netboot setup. The files in **netboot/** can be used to netboot the _atomeOS_ installer.

The easiest thing to set up is probably PXE netbooting. Untar the file **netboot/pxeboot.tar.gz** into **/srv/tftp** or wherever is appropriate for your tftp server. Set up your DHCP server to pass filename **pxelinux.0** to clients, and with luck, everything will just work.