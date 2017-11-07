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
* an positive int `c`

`hello_world` will print `str` `c` times into the console.

# 