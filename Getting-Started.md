#  Getting started

This is Plan 9 for amd64 built with gcc (and soon, I hope, clang).

This file is a quick list of instructions to get you started quickly.


Prerequisites
=============

To build harvey and play with it, you need to have git, golang, qemu, gcc,
binutils and bison installed. On a Debian, Ubuntu or other .deb system,
you should be able to get going with

	sudo apt-get install git golang build-essential bison qemu-system curl


GERRIT
======

We use gerrithub.io for code-review. If you want to submit changes, go to

	https://review.gerrithub.io/#/admin/projects/Harvey-OS/harvey

and check out the repository from gerrithub rather than github. The clone
command will probably look something like this:

	git clone ssh://USERNAME@review.gerrithub.io:29418/Harvey-OS/harvey

You'll need to bootstrap everything the first time:

	cd harvey
	./bootstrap.sh
This will set up the git repo for code review and build the build tool. You should now be able to build everything by running

	. envsetup
	build

Once building is complete, you can try booting the kernel with qemu

	(cd sys/src/9/amd64 && sh ../../../../util/QRUN)

Next you should find a bug somewhere in harvey and fix it. In general, the
util/build tool "just works" in any subdirectory, so you can also build just
the stuff you are looking at, too, eg.

	cd sys/src/cmd/aux
	build aux.json

Let's say you found a bug and the files you needed to change were
sys/src/9/ip/tcp.c and sys/src/9/ip/ipaux.c. To submit this for review, you do

	git add sys/src/9/ip/tcp.c
	git add sys/src/9/ip/ipaux.c
	git diff --staged # to check that the patch still makes sense
	git commit -m 'your description of the patch'
	git push

Note the lack of qualifiers in the last push command. It is important,
because it needs to be pushed to "origin HEAD:refs/for/master" for review
(and not to master). This will generate a code-review change request, others
will review it, and if it looks good we will merge it to the mainline repo
using gerrithub.io.

If your patch needs further work (you notice something wrong with it yourself,
or someone suggests changes), you can just edit the affected files and then
amend the change list as follows

	git add sys/src/9/ip/tcp.c
	git commit --amend
	git push

More information on using Gerrit can be found on the gerrithub.io website.


Getting go9p to serve your files
================================

The currently recommended way of doing this is to run go9p/ufs as the file
server for harvey. You can get go9p/ufs in the following way

	cd util
	mkdir go
	cd go
	export GOPATH=$(pwd)
	go get github.com/rminnich/go9p/ufs
	cp bin/ufs ..

After these, you have util/ufs, and you can use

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
