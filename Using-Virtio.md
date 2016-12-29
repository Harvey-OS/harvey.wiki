# Using Virtio

With the recent merges, Harvey is now capable of using the Virtio capabilities provided by QEMU. Here is a brief guide how to set it up on both guest and host sides.

## Native 9p 

A well-known capability of QEMU is to provide access to any host directory via 9p to a guest which has to use a specialized virtio device in order to access them. The actual implementation is based on the 9p2000.u (or .L) flavors of 9p, but the Harvey kernel-level driver performs the necessary protocol translation by stripping extra message elements, so the rest of the Harvey kernel is not confused.

Each host share should be properly tagged in order for guests to distinguish between them. For use with Harvey, mount tags should not contain spaces and colons.

### Setup on the host side

See [this](http://wiki.qemu.org/Documentation/9psetup) page for general information. Example setup is below (a fragment from a typical shell script to run Harvey in QEMU):

```
qemu-system-x86_64 \
-append "..."
...

-device virtio-9p-pci,fsdev=hrvtmp,mount_tag=harvtmp \
-fsdev local,path=$HARVEY/usr/harvey/tmp,id=hrvtmp,security_model=none \

...

-kernel $HARVEY/sys/src/9/amd64/harvey.32bit $*
```
Here, ```$HARVEY``` should point to the root directory of Harvey source tree, and ```/usr/harvey/tmp``` will be visible in Harvey as ```/tmp``` (just for example).

### Setup on the Guest Side

The list of available mount tags is provided via the ```/dev/mtags``` (served by the console driver):

```
--r--r--r-- P 0 harvey harvey 0 Feb  7  2006 /dev/mtags

term% cat /dev/mtags
harvtmp:-
hosttmp:-
```
For each tag, a column separated list is provided. the first token being the tag name. Unmounted tags have a hyphen after the first colon.

In order to mount a tag, the following format of a command is used:

```
mount -d '#9' /dev/null /mnt/xxx harvtmp
```

What matters here: use the '#9' mount device in order to get proper translation of the protocol (the standard '#M' device does not support 9p2000.u, and '#9' is a "phantom" device on top of '#M' which takes care of it). The first command parameter, ```/dev/null``` can be arbitrary existing file, it will not be accessed, and is needed here just as a placeholder. The next parameter is the mount point location, provided as usual. The last parameter, ```harvtmp``` is mandatory. It is the "spec" in the mount parlance, and must contain the mount tag to identify the host share to be mounted.

After the command above, the contents of /dev/mtags is now presented differently:

```
harvtmp:9P2000.u:131096:2:2
hosttmp:-
```

the first tag is now mounted, so its line now displays tag name, protocol version, message size, PID cache use and PID cache hits numbers (the PID cache is needed to provide proper ordering of 9p messages transmitted over the virtqueue as the QEMU native 9p implementation requires).

#### Known bugs

* Unmounting of a tag is not properly detected, so even after ```unmount /mnt/xxx``` the contents of ```/dev/mtags``` remains unchanged.

* If a host directory contains "non-regular" files (e. g. sockets) reading the directory contents causes "malformed stat buffer" error.

## 9p over Virtio-serial-pci

[TBD]