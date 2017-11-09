# Disclaimer
During the preparation of this workshop I've worked with [Ubuntu 16.04.1 LTS 64bit](http://releases.ubuntu.com/16.04/ubuntu-16.04.1-desktop-amd64.iso) as a virtual machine.
in general this could also work on mac or any other linux distribution, feel free to consult with the [mit instruction page](https://pdos.csail.mit.edu/6.828/2014/tools.html) to take on the adventure.

# Requirements
* 2 cpus
* at least 2 GB of ram in order to have enough ram for the qemu virtual machine

# Installation
```
# install tools
sudo apt-get install -y build-essential gdb gcc-multilib qemu git
# clone the repo
cd ~/
git clone https://github.com/ranl/xv6-public
cd xv6-public
# setup gdb configuration
gdb_config="add-auto-load-safe-path $(realpath .gdbinit)"
if ! grep -q "^${gdb_config}" ~/.gdbinit ; then echo ${gdb_config} >> ~/.gdbinit ; fi
```

# Optional - setup bash aliases
```
alias xv6='make qemu-nox'
alias xv6-debug='make qemu-nox-gdb'
```

# Sanity check
### validate that the tool chain is installed properly
```
$ objdump -i | grep -A 2 elf32-i386
elf32-i386
 (header little endian, data little endian)
  i386

$ gcc -m32 -print-libgcc-file-name
/usr/lib/gcc/x86_64-linux-gnu/<VERSION>/32/libgcc.a
```
### make the kernel and launch the qemu emulator
```
make qemu-nox
# while in the qemu emulator you can exit by hitting <control a+x>
# if we would like qemu running in a seperate window,
# you can do so by using the `make qemu` target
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