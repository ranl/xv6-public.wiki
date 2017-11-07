1. did you get a strange message from the kernel after executing the `hello_world` app? why is that? can you fix it?
1. what is the purpose of the [syscall user-mode definition file](https://github.com/ranl/xv6-public/blob/master/user.h) ? can we manage without it ?
1. look at the [`kill()`](https://github.com/ranl/xv6-public/blob/master/user.h#L12) syscall, how are we passing the `pid` argument from the user to the kernel ?
1. are the xv6 syscalls are statically or dynamically linked into the user-mode apps? (hint: look at the Makefile)