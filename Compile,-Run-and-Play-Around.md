### Make the kernel
```
cd ~/xv6-public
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
xv6 $ ls
xv6 $ echo shalom
# while in the qemu emulator you can exit by hitting <ctrl a+x>
```

### Run xv6 with gdb
In this section we will run `xv6` with our beloved debugger `gdb`. this will allow us to add breakpoints and debug our kernel when needed.

### 1. Run xv6 in debug mode
```
# open a terminal and run the command below to launch xv6
cd ~/xv6-public
# compile and run xv6 with gdb support
xv6-debug
```

Once you ran xv6 as above you won't get prompted and xv6 will wait for a debugger to attach, you should see something like:

```
...
...
166704 bytes (167 kB, 163 KiB) copied, 0.000563463 s, 296 MB/s
sed "s/localhost:1234/localhost:26000/" < .gdbinit.tmpl > .gdbinit
*** Now run 'gdb'.
qemu-system-i386 -nographic -hdb fs.img xv6.img -smp 2 -m 512  -S -gdb tcp::26000
WARNING: Image format was not specified for 'fs.img' and probing guessed raw.
         Automatically detecting the format is dangerous for raw images, write operations on block 0 will be restricted.
         Specify the 'raw' format explicitly to remove the restrictions.
WARNING: Image format was not specified for 'xv6.img' and probing guessed raw.
         Automatically detecting the format is dangerous for raw images, write operations on block 0 will be restricted.
         Specify the 'raw' format explicitly to remove the restrictions.

```

### 2. Run gdb to attach to xv6
```
# open another terminal and launch gdb from the xv6 directory
cd ~/xv6-public
gdb
# now you are attached to xv6
```

### 3. Setup a breakpoint

Let's setup a breakpoint at the [`fork()`](https://github.com/ranl/xv6-public/blob/master/sysproc.c#L13) system call.

```
(gdb) break sysproc.c:13
Breakpoint 1 at 0x80106440: file sysproc.c, line 13.
(gdb)
# and let's continue the xv6 execution using the "c" command
(gdb) c
Continuing.
```

Looking at the xv6 terminal you should see output similar to this one:

```
cpu1: starting
cpu0: starting
reak sysproc.c:13sb: size 1000 nblocks 941 ninodes 200 nlog 30 logstart 2 inodestart 32 bmap start 58
init: starting sh

```

This means that xv6 is stopped, let's look at our gdb terminal. you should see something like:

```
[Switching to Thread 2]
The target architecture is assumed to be i386
=> 0x80106440 <sys_fork+6>:     call   0x80104738 <fork>

Thread 2 hit Breakpoint 1, sys_fork () at sysproc.c:13
13        return fork();
(gdb)
```

Meaning that we hit the breakpoint! this is probably the first time `fork()` is being called, which is in order to execute the shell. Let's take a look at the stacktrace:

```
# run `bt` in gdb to view the stacktrace
(gdb) bt
#0  sys_fork () at sysproc.c:13
#1  0x80105685 in syscall () at syscall.c:133
#2  0x80106848 in trap (tf=0x8dffffb4) at trap.c:43
#3  0x8010663a in alltraps () at trapasm.S:23
#4  0x8dffffb4 in ?? ()
Backtrace stopped: previous frame inner to this frame (corrupt stack?)
(gdb)
# for more gdb commands see the docs in https://sourceware.org/gdb/onlinedocs/gdb
```

We can see that indeed we caught the `fork()` system call in `sysproc.c:13`, which was called by [`syscall.c:133`](https://github.com/ranl/xv6-public/blob/master/syscall.c#L133) which was called by [`trap.c:43`](https://github.com/ranl/xv6-public/blob/master/trap.c#L43) which was called by [`trapasm.S:23`](https://github.com/ranl/xv6-public/blob/master/trapasm.S#L23). (mmm... who called `trapasm.S:23` ...?)

Let's continue the execution to get our shell

```
(gdb) c
Continuing.

```

And now let's try to run our our process, for example `ls`

```
# In the xv6 terminal type ls and enter
xv6 $ ls
```

Again you will see that xv6 is stopped, go again to the gdb terminal and see the stacktrace. it will be the same one =)

```
# If we want to disable all the breakpoints we can use the "disable breakpoints"
(gdb) disable breakpoints
# Or we can continue the execution again using the "c" command"
(gdb) c
Continuing.

```

Congrats! You can now compile, run and debug the xv6 kernel 👏👏👏 