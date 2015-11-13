#Linux vs Mac OS

As the tools to build Harvey are available at both platforms, you can use any. But there are some advantages choosing Linux:

- Qemu has kvm, so Harvey boot really fast.
- It's easier to set the toolchain, so you get to the work faster
- More stable results, as the updates provided by Apple tends to break the toolchain.

## Getting Linux on Mac

Between all the options that Linux offers, the one with the most friendly environment for mac is Ubuntu (community, installation and bugs solutions). So this guide will focus on that flavor.

### Mac side

Reduce your mac partition, check if you have the recovery partition, else google how  to get it.
Use Mac Linux USB Loader to create an USB bootable disc of Ubuntu 15.4 or 15.10

### Ubuntu installation side

Do NOT remove recovery partition and also make a backup of it. Make a grub partition if there's not one already.
(To force boot using grub partition, google about how to use recovery partition to set the boot partition)
If your system gets hot, install macfanctl.
If is an iMac 2011 and there's no sound over headphone, google "imac model 27 intel alsa".

### User the beginners guide to use Harvey