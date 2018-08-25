# WIP!

This document aims to show how to create various types of Harvey images.  Currently we only document the creation of standalone qcow2 or raw images for use in QEMU.  At a later date we will show how to burn that to USB.

### Todo
 - Combine steps 2 and 3 (requires being able to shutdown)
 - Steps to write image to USB
 - Improve performance
 - Improve prepfs script

## Standalone Harvey qcow2 image

### 1. Build harvey
```
./util/build
```

### 2. Build image
```
cd util
sudo go run syslinux.go -imgtype qcow2
```

### 3. Populate filesystem
 Here, select the 3rd option from the syslinux menu and.... wait.... for a long time

```./GO9PIMG```

### 4. Run standalone Harvey
Now select the 1st option - Harvey with local filesystem.

```./GO9PIMG```