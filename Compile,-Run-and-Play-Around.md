### Make the kernel
```
cd ~/xv6-public
# compile and run xv6
xv6
# count the files in the repo
ls -l | wc -l
make
# see how many new files were created
ls -l | wc -l
# reset the repo back
make clean
```

### Make the kernel and launch the qemu emulator
```
cd ~/xv6-public
# compile and run xv6
xv6
# In the emulator poke around a bit
ls
echo shalom
# while in the qemu emulator you can exit by hitting <ctrl a+x>
```

### Run xv6 with gdb
```
# open a terminal and run the command below to launch xv6
cd ~/xv6-public
# compile and run xv6 with gdb support
xv6-debug

# open another terminal and launch gdb from the xv6 directory
cd ~/xv6-public
gdb
# setup a breakpoint at the `fork()` system call
(gdb) break sysproc.c:13
# type `c` in order to continue execution
(gdb) c
# run ls from the xv6 shell and see that execution had stopped
# run `bt` in gdb to view the stacktrace
(gdb) bt
# for more gdb commands see the docs in https://sourceware.org/gdb/onlinedocs/gdb
```