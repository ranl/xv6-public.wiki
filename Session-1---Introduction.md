# What we will go over ?
In this session we will go over the xv6 development environment:
* setup the development environment
* get familiar with the code-base
* compile and run the xv6 kernel
* write our first hello world code in the kernel

## 1. Development environment setup
Before we begin something we should have a proper environment, follow [these instructions](Development-Environment-Setup) in order to get your environment ready

## 2. Compile and run the kernel
xv6 uses a good old `Makefile` in order to manage the build process. and we will use the [qemu](http://wiki.qemu.org/Main_Page) emulator in order to run it.

## 2. Get familiar with the code
Under this repository with have in general 3 types of files:

1. [Utils](Code-Structure#utils) - misc utilities we use in compile and build time of the kernel and the filesystem
1. [User-Mode](Code-Structure#user-mode) - xv6 user-mode programs where we can use within the xv6 system
1. [Kernel](Code-Structure#kernel) - all the kernel related code, this is where we will spend most of our time =)