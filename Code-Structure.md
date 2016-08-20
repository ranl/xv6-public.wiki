# Utils
Miscellaneous utilities and files for compilation and development 
* [Makefile](https://github.com/ranl/xv6-public/blob/master/Makefile) - the Makefile of the kernel, usermode programs & filesystem image
* [kernel.ld](https://github.com/ranl/xv6-public/blob/master/kernel.ld) - the kernel's linker configuration
* [vectors.pl](https://github.com/ranl/xv6-public/blob/master/vectors.pl) - used in the Makefile in order to generate the IDT

# User Programs
These are user-mode application which are being compiled into the filesystem of the xv6 system. when you launch xv6 these programs will be available, execute `ls` to see them. you can get a quick list of them by looking at the [Makefile](https://github.com/ranl/xv6-public/blob/master/Makefile#L159).
* [cat.c](https://github.com/ranl/xv6-public/blob/master/cat.c)
* [echo.c](https://github.com/ranl/xv6-public/blob/master/echo.c)
* [forktest.c](https://github.com/ranl/xv6-public/blob/master/forktest.c)
* [grep.c](https://github.com/ranl/xv6-public/blob/master/grep.c)
* [init.c](https://github.com/ranl/xv6-public/blob/master/init.c)
* [kill.c](https://github.com/ranl/xv6-public/blob/master/kill.c)
* [ln.c](https://github.com/ranl/xv6-public/blob/master/ln.c)
* [ls.c](https://github.com/ranl/xv6-public/blob/master/ls.c)
* [mkdir.c](https://github.com/ranl/xv6-public/blob/master/mkdir.c)
* [rm.c](https://github.com/ranl/xv6-public/blob/master/rm.c)
* [sh.c](https://github.com/ranl/xv6-public/blob/master/sh.c)
* [stressfs.c](https://github.com/ranl/xv6-public/blob/master/stressfs.c)
* [usertests.c](https://github.com/ranl/xv6-public/blob/master/usertests.c)
* [wc.c](https://github.com/ranl/xv6-public/blob/master/wc.c)
* [zombie.c](https://github.com/ranl/xv6-public/blob/master/zombie.c)

# Segmentation
* [asm.h](https://github.com/ranl/xv6-public/blob/master/asm.h) - assembler macros to create x86 segments

# Virtual Memory
* [kalloc.c](https://github.com/ranl/xv6-public/blob/master/kalloc.c) - physical memory allocator

# Interrupts
* [ioapic.c](https://github.com/ranl/xv6-public/blob/master/ioapic.c) - I/O Advanced Programmable Interrupt Controller implementation
* [lapic.c](https://github.com/ranl/xv6-public/blob/master/ioapic.c) - non-I/O interrupts handling

# System Calls
* [exec.c](https://github.com/ranl/xv6-public/blob/master/exec.c) - the `exec()` syscall

# Files
* [file.c](https://github.com/ranl/xv6-public/blob/master/file.c) / [file.h](https://github.com/ranl/xv6-public/blob/master/file.h)- file descriptors table and read/write implementations
* [fcntl.h](https://github.com/ranl/xv6-public/blob/master/fcntl.h) - files permission macros

# File System
* [fs.c](https://github.com/ranl/xv6-public/blob/master/fs.c) / [fs.h](https://github.com/ranl/xv6-public/blob/master/fs.h) - file system implementation

# Disk Operations
* [bio.c](https://github.com/ranl/xv6-public/blob/master/bio.c) / [buf.h](https://github.com/ranl/xv6-public/blob/master/buf.h) - disk block cache
* [log.c](https://github.com/ranl/xv6-public/blob/master/log.c) - disk log (journaling) implementation 
* [ide.c](https://github.com/ranl/xv6-public/blob/master/ide.c) - IDE driver

# Boot

## Early stage boot
* [bootasm.S](https://github.com/ranl/xv6-public/blob/master/bootasm.S) - set 32bit mode and jump to C code
* [bootmain.c](https://github.com/ranl/xv6-public/blob/master/bootmain.c) - load the kernel from disk into memory and jump there

## Rest of the boot process
* [entry.S](https://github.com/ranl/xv6-public/blob/master/entry.S) - the kernel entry point initial paging settings and jump to `main()`
* [entryother.S](https://github.com/ranl/xv6-public/blob/master/entryother.S) - entry point for all the non-boot CPUs
* [main.c](https://github.com/ranl/xv6-public/blob/master/main.c) - the first kernel `main()` function
* [initcode.S](https://github.com/ranl/xv6-public/blob/master/initcode.S) - the kernel code which calls `exec()` to the first process (init)

# Misc
* [console.c](https://github.com/ranl/xv6-public/blob/master/console.c) - user console
* [kbd.c](https://github.com/ranl/xv6-public/blob/master/kbd.c) / [kbd.h](https://github.com/ranl/xv6-public/blob/master/kbd.h) - keyboard driver
* [defs.h](https://github.com/ranl/xv6-public/blob/master/defs.h) - all public functions definitions
* [elf.h](https://github.com/ranl/xv6-public/blob/master/elf.h) - [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) structs

# TBD - not sure / haven't used them yet
* [date.h](https://github.com/ranl/xv6-public/blob/master/date.h)







* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)
* [](https://github.com/ranl/xv6-public/blob/master/)