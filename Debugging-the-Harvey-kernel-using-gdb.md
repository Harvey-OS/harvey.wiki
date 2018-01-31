This is a short note describing how to debug Harvey using gdb. This was tested in Ubuntu, but the procedure should be the same for other linux distros.

Terminal output us shown in `like this`, and input in **`in bold`**

### Setup.
You'll need four terminal windows:
*    Terminal 1 - Qemu monitor
*    Terminal 2 - gdb window
*    Terminal 3 - To run the Harvey script
*    Terminal 4 - Telnet window to connect to Harvey while its running.  This one is optional, you could always type directly into the Qemu window if you prefer.

### Step 1.
Find out the terminal for Terminal 1 name using the tty command, then sleep the terminal before the debugger starts:

<pre>
keef@envy:~/src/harvey$ <b>tty</b>
/dev/pts/24
keef@envy:~/src/harvey$ <b>sleep 4000</b>
</pre>

keep this name handy, you'll need it for the Harvey start command.
### Step 2.
in Terminal 3, enter the start command:

<pre>
keef@envy:~/src/harvey$ <b>(export HARVEY=$(pwd) && cd sys/src/9/amd64 && sh ../../../../util/GO9PRUN --monitor /dev/pts/24)</b>
</pre>

Terminal 1 should print a message like:

	keef@envy:~/src/harvey$ QEMU 2.2.0 monitor - type 'help' for more information 
	(qemu)

### Step 3.

Switch to terminal 2 and start gdb:

<pre>
keef@envy:~/src/harvey$ <b>gdb sys/src/9/amd64/harvey</b>
GNU gdb (Ubuntu 7.9-1ubuntu1) 7.9
Copyright (C) 2015 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
...
(gdb) <b>target remote localhost:1234</b>
Remote debugging using localhost:1234
hardhalt () at l64v.S:471
</pre>

### Step 4.
You're now connected to Harvey and can set breakpoints, as an example, I'll set a breakpoint in procopen of the proc (#p) driver (NB, this line number may change, so check the source in sys/src/9/port/devproc.c first):

<pre>
(gdb) <b>break devproc.c:407</b>
Breakpoint 1 at 0xfffffffff019def5: file ../port/devproc.c, line 407.
</pre>

### Step 5.
Now start Harvey:

<pre>
(gdb) <b>cont</b>
Continuing.
</pre>

You should see the usual boot messages in the Qemu window.

### Step 6.
Now, I'll connect to Harvey and use the `ns` command, which will call procopen:

In Terminal 4, telnet onto Harvey machine and connect the file server with entire Harvey's tree:

<pre>
~/src/harvey$ <b>`util/telnet localhost:5555</b>
harvey@cpu% <b>srv tcp!10.0.2.2!5640 k</b>
post...`  
harvey@cpu% <b>mount -a /srv/k /</b>
harvey@cpu% <b>/amd64/bin/ns</b>
</pre>

The gdb window should print a message that the breakpoint has been reached:

     Breakpoint 1, procopen (c=0xfffffffff0ff2cd0, omode=0) at ../port/devproc.c:407
     407             if(c->qid.type & QTDIR)

You can now debug using gdb as usual.

### Extra.
You can also use a gui debugger if you prefer, for example using kdbg; start the debugger using:

<pre>
keef@envy:~/src/harvey$ <b>kdbg -r localhost:1234 sys/src/9/amd64/harvey</b>
</pre>

And away you go.