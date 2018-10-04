### BUILD

You'll need to bootstrap everything the first time:

	./bootstrap.sh

This will set up the git repo for code review and build the `build` tool.
You should now be able to build everything by running

	CC=gcc ARCH=amd64 util/build

In case you want to build it with clang:

	CC=clang ARCH=amd64 util/build

For FreeBSD users who want to use gcc7:

	CC=gcc-7 ARCH=amd64 util/build

That's all what you need for [running Harvey on Qemu](https://github.com/Harvey-OS/harvey/wiki/Running-Harvey-on-Qemu)