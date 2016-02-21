How to get Prerequisites
=============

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
