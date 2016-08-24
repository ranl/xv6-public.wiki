# What we will go over ?
Every workshop should have an "hello world" of it's own. in our case we will going to do the following:

1. add a new syscall to the kernel named `hello_world()` which will (surprisingly) print the string `hello world` to the console !
1. implement a user-mode application which will use this syscall
1. add the user-mode app into the Makefile and into the filesystem
1. run the app within the xv6 shell



# Syscalls in a nutshell
TBD

# How to add a new system call





### Important files
* [user.h](https://github.com/ranl/xv6-public/blob/master/user.h) - user-mode functions definitions (syscalls & libraries)
* [usys.S](https://github.com/ranl/xv6-public/blob/master/usys.S) - system calls implementation in user-mode
* [syscall.h](https://github.com/ranl/xv6-public/blob/master/syscall.h) - system calls numbers
* [syscall.c](https://github.com/ranl/xv6-public/blob/master/syscall.c) - system calls table & helper functions
* [sysproc.c](https://github.com/ranl/xv6-public/blob/master/sysproc.c) - processes-related syscalls