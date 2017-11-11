### 1. why `alltraps`?

In order to call a system call we are setting `%eax` with our system call id and then create an interrupt using the `int` asm instruction. after that we saw that we are in kernel mode in [`alltraps`](https://github.com/ranl/xv6-public/blob/master/trapasm.S#L5).

Why is that? Why not somewhere else?

TIP: make the `vectors.S` file using the `make vectors.S` command. what is this file...?