You'll need to bootstrap everything the first time:

	./bootstrap.sh

This will set up the git repo for code review and build the `build` tool and other dependencies.
You should now be able to build everything by running

	HARVEY=$YOUR_PATH_TO_HARVEY_TREE PATH=$HARVEY/linux_amd64/bin:$PATH CC=gcc ARCH=amd64 build

In case you want to build it with clang:

	HARVEY=$YOUR_PATH_TO_HARVEY_TREE PATH=$HARVEY/linux_amd64/bin:$PATH CC=clang ARCH=amd64 build

Replace variables properly to your environment set up and operating system.
That's all what you need for [running Harvey on Qemu](https://github.com/Harvey-OS/harvey/wiki/Running-Harvey-on-Qemu)