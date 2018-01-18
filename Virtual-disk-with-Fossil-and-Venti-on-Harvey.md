## Setting up a virtual disk from Linux

This howto will do you can set up a Fossil/Venti disk, which means we'll have to manage some Plan 9 concepts around here. When we have another kind of file server, concepts will be different too.

First of all, we need to set up a disk from Linux, because Harvey's prep/fdisk utilities are not ready to prepare a disk with syslinux/extlinux as bootloader yet. Remember: Harvey is a work in progress. So first of all, let's go to create a qcow2 virtual disk for Qemu:

    qemu-img create -f qcow2 harvey.qcow2 20G

Now we need to be able to mount the disk in linux in order to make partitions on it, so:

    sudo modprobe nbd max_part=63
    sudo qemu-nbd -c /dev/nbd0 harvey.qcow2
    sudo fdisk /dev/nbd0

Once you are into fdisk, just follows the instructions to make a DOS partition: "o" for DOS partition table, "n" to create new, give it around 40MB (you won't need too much for kernel and extlinux), toggle bootable with "a" and after all of that, make a new partition of Plan 9 type (we're setting up a fossil disk and it uses Plan 9 partition type) and nothing more. You should have something like this:

    /dev/nbd0p1 *            63    80324    80262  39,2M  c W95 FAT32 (LBA)
    /dev/nbd0p2           80325 41929649 41849325    20G 39 Plan 9

Now let's go to make a DOS files system into nbd0p1:

    sudo mkdosfs /dev/nbd0p1 -s 64 -F 32 -I

And now install syslinux and copy your Harvey's kernel inside (mounting dir is optional, name it as you like).

    sudo -s
    cat /usr/lib/syslinux/mbr/mbr.bin >/dev/nbd0
    mount /dev/nbd0p1 disk/
    extlinux -i disk/
    cp ../sys/src/9/amd64/harvey.32bit disk/harvey
    exit (or ^d)

Now go to your Harvey's tree (your local copy of git repo) and read **`/util/SYSLINUX`** to set up your extlinux/syslinux installation completely, in order to have a menu and other needed things.

Then it's all ready now to boot into Harvey with our new blank disk.

## Setting up Fossil + venti from Harvey

To boot Harvey with an ahci driver and our new virtual disk:

<pre>
kvm -s -cpu Opteron_G5 -smp 8 -m 2048 -monitor stdio -serial /dev/pts/2 --machine pc -net nic,model=rtl8139 -net user,hostfwd=tcp::1522-:1522 -redir tcp:17010::17010 -redir tcp:17013::17013 -device ahci,id=ahci -drive id=disk,file=/home/elbing/source/harvey/harvey.qcow2,index=0,cache=writeback,if=none -device ide-drive,drive=disk,bus=ahci.0 -append "nobootprompt=tcp fs=10.0.2.2 auth=10.0.2.2 nvram=/boot/nvram nvrlen=512 nvroff=0" -kernel $PATHTOYOURKERNEL/harvey.32bit
</pre>

Once in Harvey, with our disk loaded but running from `ufs`, let's go to complete the set up of the disk **from Harvey**:

    # disk/mbr /dev/sdE0/data
    # disk/fdisk -aw /dev/sdE0/data
    # ls /dev/sdE0
    /dev/sdE0/ctl
    /dev/sdE0/data
    /dev/sdE0/plan9
    /dev/sdE0/raw
    # disk/prep -w -a^(nvram fossil arenas bloom isect) /dev/sdE0/plan9
    nvram 1
    fossil 2548768
    arenas 12743843
    isect 637192
    bloom 637193

Doesn't matter if this numbers are not equal to yours.
Now let's go to set up venti.

<pre>
# venti/fmtarenas arenas0 /dev/sdE0/arenas
fmtarenas /dev/sdE0/arenas: 13 arenas, 6,524,051,456 bytes storage, 524,288 bytes for index map
# venti/fmtisect isect0 /dev/sdE0/isect
fmtisect /dev/sdE0/isect: 39,727 buckets of 215 entries, 524,288 bytes for index map
</pre>

Config file for venti:

    # ed /tmp/venti.conf
    a
    /tmp/venti.conf
    index main
    isect /dev/sdE0/isect
    arenas /dev/sdE0/arenas
    addr tcp!127.0.0.1!venti
    .
    w
    (ed will print 72)
    q

Continuing with venti installation:

<pre>
# venti/fmtindex /tmp/venti.conf
fmtindex: 13 arenas, 39,727 index buckets, 6,523,838,464 bytes storage
# venti/conf -w /dev/sdE0/arenas &#60; /tmp/venti.conf
"WE ARE ASSUMING YOUR CONFIG IS LESS THAN 8k. IF NOT, THINGS WILL GO BADLY"
# venti/venti -c /dev/sdE0/arenas
2015/1120 23:46:17 venti: conf...venti/venti: mem 2,236,962 bcmem 4,473,924 icmem 6,710,886...init...icache  6,710,886 bytes = 66,728 entries; 4 scache
sync...announce tcp!127.0.0.1!venti...serving.
</pre>

**Very important!**

<pre>
<b># venti=127.0.0.1</b>
</pre>

Without it you will get dragons... continuing.

    # fossil/flfmt /dev/sdE0/fossil

You can do this file from linux and putting it into your `ufs` root or you can use `ed` as we show you with venti some lines ago, do you remember?

    # cat /tmp/flproto
    srv -p fscons
    srv fossil
    fsys main config /dev/sdE0/fossil
    fsys main open -AWP
    fsys main

    # fossil/conf -w /dev/sdE0/fossil < /tmp/flproto
    # fossil/fossil -f /dev/sdE0/fossil
    fsys: dialing venti at net!127.0.0.1!venti

Now we have the servers:

    # ls /srv
    /srv/boot
    /srv/cs
    /srv/dns
    /srv/factotum
    /srv/fossil
    /srv/fscons
    /srv/screenconsole
    /srv/slashn

So let's go to connect to file server console and make some magic things:

    # con /srv/fscons
    prompt: fsys main
    main: create /active/adm adm sys d775
    main: create /active/adm/users adm sys 664
    main: users -w
	nuser 5 len 84
    main: ^\ **<- this is ctrl+\**
    main: >>> quit

Now you'll have:

    # ls /srv
    /srv/boot
    /srv/cs
    /srv/dns
    /srv/factotum
    /srv/fossil
    /srv/fscons
    /srv/screenconsole
    /srv/slashn
    # mount -c /srv/fossil /n/fossil
    # ls /n/fossil
    /n/fossil/adm

Nice, isn't it? let's go to copy Harvey's binaries to test the disk:

    # cd /n/fossil
    # mkdir amd64
    # cd amd64
    # dircp /root/amd64 .
    # ls /root/amd64
    /root/amd64/bin
    /root/amd64/include
    /root/amd64/lib
    /root/amd64/mkfile.clang
    /root/amd64/tmp

OK, let's reboot but first let's do a snapshot:

    # con /srv/fscons
    prompt: sn^U
    main: snap -a
    archive vac:128d4b0cabb0d74f54940651a3119d9fba5a6eb4

    main: >>> quit

The vac line means the snapshot is done.

    read tcp 192.168.28.128:49848->192.168.28.129:1522: read: connection reset by peer

Just turn off it.

Assuming you rebooted Harvey using params you saw before and connecting against your `ufs` server, let's go to see what we should do to mount our venti/fossil mess manually:

    # cat /tmp/disk
    disk/fdisk -p /dev/sdE0/data > /dev/sdE0/ctl
    disk/prep -p /dev/sdE0/plan9 > /dev/sdE0/ctl
    venti/venti -c /dev/sdE0/arenas
    venti=127.0.0.1
    fossil/fossil -f /dev/sdE0/fossil

And let's go to do it:

    # ls /dev/sdE0
    /dev/sdE0/ctl
    /dev/sdE0/data
    /dev/sdE0/raw
    # disk/fdisk -p /dev/sdE0/data > /dev/sdE0/ctl
    # ls /dev/sdE0
    /dev/sdE0/ctl
    /dev/sdE0/data
    /dev/sdE0/plan9
    /dev/sdE0/raw
    # disk/prep -p /dev/sdE0/plan9 > /dev/sdE0/ctl
    # ls /dev/sdE0
    /dev/sdE0/9fat
    /dev/sdE0/arenas
    /dev/sdE0/bloom
    /dev/sdE0/ctl
    /dev/sdE0/data
    /dev/sdE0/fossil
    /dev/sdE0/isect
    /dev/sdE0/nvram
    /dev/sdE0/plan9
    /dev/sdE0/raw

Conclusion: the partitions you see are **in the driver** not on the disk, as you are acustomed.

<pre>
# venti=127.0.0.1
# venti/venti -c /dev/sdE0/arenas
2015/1120 23:37:58 venti: conf...venti/venti: mem 2,236,962 bcmem 4,473,924 icmem 6,710,886...init...icache 6,710,886 bytes = 66,728 entries; 4 scache
sync...2015/1120 23:37:59 arenas00: indexing 20416 clumps...
announce tcp!127.0.0.1!venti...serving.
# fossil/fossil -f /dev/sdE0/fossil
fsys: dialing venti at net!127.0.0.1!venti
# mount /srv/fossil /n/fossil
# ls /n/fossil
/n/fossil/adm
/n/fossil/amd64
# du -a /n/fossil | wc
    437     874   14755
# echo it is all there.
</pre>

Hey, they are all there.

Now to make the disk bootable and usable as system disk, you must copy entire tree from git repo and add harvey user to fossil.

If you arrived here, thanks for your patience and enjoy! Harvey's core team is working to make all of this better and less hellish. And researching new file servers. Come and help us :-)!