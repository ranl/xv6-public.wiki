# Important files
* [user.h](https://github.com/ranl/xv6-public/blob/master/user.h) - user-mode functions definitions (syscalls & libraries)
* [usys.S](https://github.com/ranl/xv6-public/blob/master/usys.S) - system calls implementation in user-mode
* [syscall.h](https://github.com/ranl/xv6-public/blob/master/syscall.h) - system calls numbers
* [syscall.c](https://github.com/ranl/xv6-public/blob/master/syscall.c) - system calls table & helper functions
* [sysproc.c](https://github.com/ranl/xv6-public/blob/master/sysproc.c) - processes-related syscalls

# Let's Do This!

## 1. Implement the syscall in the kernel
1. In order for the syscall to be executed properly it needs to have the following prototype `void sys_hello_world()`. this is because it will need to be added to the [syscall mapping table](https://github.com/ranl/xv6-public/blob/master/syscall.c#L102-L124).
1. Then implement the `sys_hello_world` function, which will print the "hello world" string in the `sysproc.c` file.
1. In the kernel we don't have `printf`, but we do have [`cprintf()`](https://github.com/ranl/xv6-public/blob/master/console.c#L52-L54) which is a bit different.
1. Run xv6 to see the code is able to compile.

## 2. Allocate an identifier to the new syscall
When the user ask for a syscall it actually request it's identifier, then the kernel knows which function to call based on the [syscall mapping table](https://github.com/ranl/xv6-public/blob/master/syscall.c#L102-L124).

1. Allocate a new identifier to `sys_hello_world`
1. Add the mapping in the [syscall mapping table](https://github.com/ranl/xv6-public/blob/master/syscall.c#L102-L124)

## 3. Implement the syscall in user-mode
Until now we worked on the kernel side of things, now let's provide the `hello_world()` function to the user so it could actually use it. in order to do that let's clean our repo from the build output by running `make clean` first and then try to see how `fork` is implemented and do the same for `hello_world`:

1. `cd` into the `~/xv6-public` directory
1. Compile the `cat` user-mode application by running `make clean && make _cat`
1. Now we can look at the `cat` assembly code by looking at the `cat.asm` file
1. In `cat.asm` look for the `fork` syscall and look at it's implementation and try to answer the following questions:
   1. What/where is the implementation of `fork` in C ?
   1. What/where is the implementation of `fork` in assembly ?
1. After you answered the questions below you should know how to implement the `hello_world()` syscall

TIP: If you are lost look at the [important-files](https://github.com/ranl/xv6-public/wiki/sys_hello_world()#important-files) section above.

Once you implemented the new syscall in user-mode try again to run xv6 and to see that you don't have any problems

## 4. Use `hello_world()` in user-mode
Now that the syscall is available to the user let's use it in our amazing user program [`hello_wolrd.c`](https://github.com/ranl/xv6-public/wiki/User-Program).
In `hello_wolrd.c` remove the `printf()` statement by calling the `hello_world()` syscall, then build and run xv6 to see if it works.

## 5. Bugs And Questions

If you are done go ahead over the [7. Bugs And Questions](https://github.com/ranl/xv6-public/wiki/Bugs-And-Questions) section and see if you can answer them!