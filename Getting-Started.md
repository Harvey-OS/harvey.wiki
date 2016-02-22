#  Getting started

This is Plan 9 for amd64 built with gcc (and soon, I hope, clang).

This file is a quick list of instructions to get you started quickly.


### Before you start

- [Sending a patch](https://github.com/Harvey-OS/harvey/blob/master/.github/CONTIRIBUTING.md)

### How to get Prerequisites

To build harvey and play with it, you need to have `git`, `golang`, `qemu`, `gcc`,
`binutils` and `bison` installed. On a Debian, Ubuntu or other .deb system,
you should be able to get going with

	sudo aptitude install git golang build-essential bison qemu-system

If you are on a Mac, you should install macports (https://www.macports.org/) and do

	port install x86_64-elf-gcc
	port install x86_64-elf-binutils
	port install qemu
	export TOOLPREFIX=x86_64-elf-

or if you use homebrew (https://http://brew.sh/)

 	brew tap sevki/gcc_cross_compilers
	brew install sevki/gcc_cross_compilers/x86_64-elf-gcc
	brew install qemu go
	export TOOLPREFIX=x86_64-elf-

### BUILD

You'll need to bootstrap everything the first time:

	./bootstrap.sh

This will set up the git repo for code review and build the `build` tool.
You should now be able to build everything by running

	build

Once building is complete, you can try booting the kernel with qemu

	(cd sys/src/9/amd64 && sh ../../../../util/QRUN)

### Getting ninep to serve your files

The currently recommended way of doing this is to run ninep/server/example/ufs as the file
server for harvey. Usually bootstrap.sh script will do this for you, but if you love some craft you can get ninep in the following way

	export GOPATH=$(pwd)/util
	export GOBIN=$(pwd)/util
	go install github.com/rminnich/ninep/srv/examples/ufs

After these, you have util/ufs and you must add a "harvey" user to your linux system, then you can use

	(export HARVEY=$(pwd) && cd sys/src/9/amd64 && sh ../../../../util/GO9PRUN)

to boot with ufs serving the harvey directory for your harvey instance. Once
harvey is up, you can telnet onto it with

	util/telnet localhost:5555

Where 5555 is forwarded to the harvey instance. This gives you a prompt 
without any security. Once you have the prompt, you can mount the harvey
directory as your root like this (10.0.2.2 is what qemu has as the host)

	srv tcp!10.0.2.2!5640 k
	mount -a /srv/k /

Getting rio GUI on Harvey
=========================

You can use [drawterm](https://github.com/0intro/drawterm) to have rio working. We put appropiate port redirection
in GO9PRUN:

	-net user,hostfwd=tcp::5555-:1522 \
	-net dump,file=/tmp/vm0.pcap \
	-redir tcp:9999::9 \
	-redir tcp:17010::17010 \
	-redir tcp:17013::17013 \

Also you can start a terminal with native rio using vesa driver setting up append params to something like this:

	-append "service=terminal nobootprompt=tcp fs=10.0.2.2 auth=10.0.2.2 nvram=/boot/nvram nvrlen=512 nvroff=0 mouseport=ps2 vgasize=1024x768x8 monitor=vesa" \

Come to our [list](http://groups.google.com/forum/#!forum/harvey) to see and learn more things. Don't forget looking at ["Virtual disk with Fossil and Venti on Harvey"](https://github.com/Harvey-OS/harvey/wiki/Virtual-disk-with-Fossil-and-Venti-on-Harvey) section for how to setup your disk.
