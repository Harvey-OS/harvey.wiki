# The basics

The gdbserver, now built as a standard part of harvey, assumes gdb control on fd 0. This is fine; you just need to set it up to run under listen1, viz:

    aux/listen1 -tv tcp!*!12345 /bin/gdbserver

If you're using one of the scripts in `util`, you'll also need to tell qemu to forward the port. Be aware that these scripts run with `-s` by default, meaning qemu itself will have a debugger running on port 1234.

# Start debugging

Let's pretend you want to debug `cat` on an amd64 machine, and your harvey host is at `harvey`, listening on port 12345:

    gdb amd64/bin/cat
    (gdb) target remote harvey:12345

(how to we list and select the process again?)
