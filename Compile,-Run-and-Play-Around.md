### make the kernel and launch the qemu emulator
```
make qemu-nox
# while in the qemu emulator you can exit by hitting <control a+x>
```

### Try to see which command you have available
```
# inside xv6
ls
echo shalom
```

### run xv6 with gdb
```
# open a terminal and run the command below to laucnh xv6
make qemu-nox-gdb
# open another terminal and launch gdb from the xv6 directory
cd ~/xv6-public
gdb
# setup a break point at the `fork()` system call
(gdb) break sysproc.c:13
# type `c` in order to continue execution
(gdb) c
# run ls from the xv6 shell and see that execution had stopped
# run `bt` in gdb to view the stacktrace
(gdb) bt
# for more gdb commands see the docs in https://sourceware.org/gdb/onlinedocs/gdb
```