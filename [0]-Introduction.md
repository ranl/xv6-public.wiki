# Requirements
In order to do this workshop you will need to:

1. have a basic understanding in [C](http://www.tutorialspoint.com/cprogramming/)
1. have a basic understanding in [At&t x86 assembly](https://en.wikibooks.org/wiki/X86_Assembly/GAS_Syntax) (the code is extremely trivial so don't be scared)
1. a cup of coffee / beer / whisky ;)

# What we will go over ?
In this session we will go over the xv6 development environment:
* setup the development environment
* get familiar with the code-base
* compile and run the xv6 kernel

## 1. Development environment setup
Before we begin something we should have a proper environment, follow [these instructions](Development-Environment-Setup) in order to get your environment ready

## 2. Understanding the Makefile
xv6 uses a good old `Makefile` in order to manage the build process. if it's been a while since you've looked at a Makefile see [this link](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html) to get some help. specifically look at `$@`, `$^` and `$*`. the Makefile job is to build:

1. the [xv6 user-mode applications](https://github.com/ranl/xv6-public/blob/master/Makefile#L137-L142)
1. the [kernel](https://github.com/ranl/xv6-public/blob/master/Makefile#L114)
1. the [filesystem](https://github.com/ranl/xv6-public/blob/master/Makefile#L176-L177)
1. the [bootblock](https://github.com/ranl/xv6-public/blob/master/Makefile#L94-L100)
1. the [xv6 image](https://github.com/ranl/xv6-public/blob/master/Makefile#L84) which contains the kernel + bootblock

in addition the Makefile provides [targets](https://github.com/ranl/xv6-public/blob/master/Makefile#L215-L233) to run xv6 using the [qemu](http://wiki.qemu.org/Main_Page) emulator.

for more info you can see the [mit docs](https://pdos.csail.mit.edu/6.828/2014/labguide.html) or just look at the code =)

## 3. Helpful build output
Notice that (almost) for each target in the Makefile we produce the following:

1. `.o` - is the compiled pre-linked file
1. `.asm` - contains the actual `C` code of the binary with an additional annotations of assembly code
1. `.sym` - contains the symbol table of the binary
1. `.d` - the target dependencies from the Makefile

While now this might look not important, it could be very helpful in the future so keep it in mind.

## 4. Get familiar with the code
Under this repository with have in general 3 types of files:

1. [Utils](Code-Structure#utils) - misc utilities we use in compile and build time of the kernel and the filesystem
1. [User-Mode](Code-Structure#user-mode) - xv6 user-mode programs where we can use within the xv6 system
1. [Kernel](Code-Structure#kernel) - all the kernel related code, this is where we will spend most of our time =)