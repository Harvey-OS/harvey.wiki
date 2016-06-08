<pre>
kvm -s -m 2048 -monitor stdio -serial /dev/pts/2 -machine pc -net nic,model=rtl8139 -net user,hostfwd=tcp::1522-:1522 -redir tcp:17010::17010 -redir tcp:17013::17013 -drive file=$PATHTO/harvey.qcow2,media=disk,index=0,cache=writeback -cdrom /dev/cdrom -append "service=terminal nobootprompt=tcp fs=10.0.2.2 auth=127.0.0.1 user=harvey nvram=/boot/nvram nvrlen=512 nvroff=0 mouseport=ps2 vgasize=1024x768x8 monitor=vesa" -kernel sys/src/9/amd64/harvey.32bit -vga vmware
</pre>

$PATHTO must be replaced where you put your image disk.

Also:

sys/src/9/amd64/build.json:

<pre>
                                "Sd": [
                                       "sdata",
                                       "sdiahci"
                                ],
                                "Uart": [
                                        "i8250",
</pre>