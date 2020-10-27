# WIP!

This document aims to show how to create various types of Harvey images.  Currently we only document the creation of standalone qcow2 or raw images for use in QEMU.  At a later date we will show how to burn that to USB.

This covers only the Linux recipe, because exclusive things like `modprobe` or nbd driver are used for mounting the QEMU virtual disk at some point. Which means that it will not work on BSD or Darwin (MacOS) systems.

### Todo
 - Combine steps 2 and 3 (requires being able to shutdown)
 - Improve performance
 - Improve prepfs script

### 1. Prerequisites
In addition to the prerequisites of Harvey to compile, you need to install extlinux package

```
sudo apt-get install extlinux
```

### 2. Build Harvey
```
HARVEY=$(pwd) PATH=$HARVEY/linux_amd64/bin:$PATH CC=gcc ARCH=amd64 build
```


## Standalone Harvey qcow2 image

### 1. Build qcow2 image
```
cd util
sudo ./syslinux -imgtype qcow2
```

### 2. Populate filesystem
Select the 3rd option from the syslinux menu and.... wait.... for a long time

```./GO9PIMG```

### 4. Run standalone Harvey
Select the 1st option - 'Harvey with local filesystem'.

```./GO9PIMG```


## Standalone Harvey USB image

### 1. Build raw image
```
cd util
sudo ./syslinux -imgtype raw
```

### 2. Write to USB

Assuming your USB stick is at `/dev/sdc` (check with `lsblk` first!)
```sudo dd if=harvey.raw  of=/dev/sdc bs=1MB status=progress```

### 2. Boot and populate filesystem
(TBC) Boot USB on Real Harware and select the 3rd option from the syslinux menu and.... wait.... for a long time

```./GO9PIMG```

### 4. Run standalone Harvey
(TBC) Boot again on Real Hardware and select the 1st option - 'Harvey with local filesystem'.

```./GO9PIMG```
