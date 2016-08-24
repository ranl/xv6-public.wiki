# What we will go over ?
Every workshop should have an "hello world" of it's own. in our case we will going to do the following:

1. add a new syscall to the kernel named `hello_world()` which will (surprisingly) print the string `hello world` to the console !
1. implement a user-mode application which will use this syscall
1. add the user-mode app into the Makefile and into the filesystem
1. run the app within the xv6 shell



# Syscalls in a nutshell
TBD

# How to add a new system call
## 1. implement the syscall in the kernel

1. the syscall should be implemented somewhere in the kernel, look through the [syscall mapping table](https://github.com/ranl/xv6-public/blob/master/syscall.c#L102-L124) and find a file that contains one of the syscalls there. it doesn't really matter which, just pick a file.
1. then implement the `sys_hello_world` function, which will print the "hello world" string.
1. run xv6 to see the code is able to compile

## 2. allocate an identifier to the new syscall
when the user ask for a syscall it actually request it's identifier, then the kernel knows which function to call based on the [syscall mapping table](https://github.com/ranl/xv6-public/blob/master/syscall.c#L102-L124).

1. allocate a new identifier to `sys_hello_world`
1. add the mapping in the syscall mapping table

## 3. aa



### Important files
* [user.h](https://github.com/ranl/xv6-public/blob/master/user.h) - user-mode functions definitions (syscalls & libraries)
* [usys.S](https://github.com/ranl/xv6-public/blob/master/usys.S) - system calls implementation in user-mode
* [syscall.h](https://github.com/ranl/xv6-public/blob/master/syscall.h) - system calls numbers
* [syscall.c](https://github.com/ranl/xv6-public/blob/master/syscall.c) - system calls table & helper functions
* [sysproc.c](https://github.com/ranl/xv6-public/blob/master/sysproc.c) - processes-related syscalls