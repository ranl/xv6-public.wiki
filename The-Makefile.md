xv6 uses a good old `Makefile` in order to manage the build process. if it's been a while since you've looked at a Makefile see [this link](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html) to get some help. specifically look at `$@`, `$^` and `$*`. the Makefile job is to build:

1. the [xv6 user-mode applications](https://github.com/ranl/xv6-public/blob/master/Makefile#L159-L174)
1. the [kernel](https://github.com/ranl/xv6-public/blob/master/Makefile#L114)
1. the [filesystem](https://github.com/ranl/xv6-public/blob/master/Makefile#L176-L177)
1. the [bootblock](https://github.com/ranl/xv6-public/blob/master/Makefile#L94-L100)
1. the [xv6 image](https://github.com/ranl/xv6-public/blob/master/Makefile#L84) which contains the kernel + bootblock

In addition the Makefile provides [targets](https://github.com/ranl/xv6-public/blob/master/Makefile#L215-L233) to run xv6 using the [qemu](http://wiki.qemu.org/Main_Page) emulator. but we will be using the aliases `xv6` and `xv6-debug`.

For more info you can see the [mit docs](https://pdos.csail.mit.edu/6.828/2014/labguide.html) or just look at the code =)