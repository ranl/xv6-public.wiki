# Reading Arguments

In kernel mode we can read the user's stack, which holds the arguments, for example see the:
* [`sys_open()` system call](https://github.com/ranl/xv6-public/blob/master/sysfile.c#L284)
* [`argstr()` helper function](https://github.com/ranl/xv6-public/blob/master/syscall.c#L72)
* [`argint()` helper function](https://github.com/ranl/xv6-public/blob/master/syscall.c#L46)

# What To Do

`hello_world()` at the moment is pretty useless, let's improve it a bit to the following

```
void hello_world(char* str, int c);
```

`hello_world` will receive from the user:
* NULL-terminated string from the user `str`
* A positive integer `c`

`hello_world` will print `str` `c` times into the console.

# Do It!

1. Implement the changes to the syscall
   1. Change `sys_hello_world()` to read the arguments like the `sys_open()` syscall is doing.
   1. Change the user.h prototype to match the new arguments
1. Change our `hello_world` user program to call the system call correctly
1. Run xv6 and test your changes