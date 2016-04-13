# The basics

The gdbserver, now built as a standard part of harvey, assumes gdb control on fd 0. This is fine; you just need to set it up to run under listen1, viz:

    aux/listen1 -tv tcp!*!1234 /bin/gdbserver

# Start debugging

Let's pretend you want to debug pdksh, and your harvey host is at 192.168.28.129
    gdb pdksh
    (gdb) target remote 192.168.28.128:1234

(how to we list and select the process again?
