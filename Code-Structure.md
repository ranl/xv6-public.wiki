# Utils
Miscellaneous utilities and files for compilation and development 
* [Makefile](https://github.com/ranl/xv6-public/blob/master/Makefile) - the Makefile of the kernel, usermode programs & filesystem image
* [kernel.ld](https://github.com/ranl/xv6-public/blob/master/kernel.ld) - the kernel's linker configuration
* [vectors.pl](https://github.com/ranl/xv6-public/blob/master/vectors.pl) - used in the Makefile in order to generate the IDT
* [mkfs.c](https://github.com/ranl/xv6-public/blob/master/mkfs.c) - a standard C program to create the xv6 file system image (not used within xv6 as a user-mode program)

# User-Mode
## Libraries
user-mode libraries which are accessible for xv6 user-mode applications.
* [ulib.c](https://github.com/ranl/xv6-public/blob/master/ulib.c) - misc user-mode functions
* [umalloc.c](https://github.com/ranl/xv6-public/blob/master/umalloc.c) - `malloc()` implementation
* [user.h](https://github.com/ranl/xv6-public/blob/master/user.h) - user-mode functions definitions (syscalls & libraries)
* [usys.S](https://github.com/ranl/xv6-public/blob/master/usys.S) - system calls implementation in user-mode
* [printf.c](https://github.com/ranl/xv6-public/blob/master/printf.c) - `printf()` implementation
* [stat.h](https://github.com/ranl/xv6-public/blob/master/stat.h) - file `stat` struct
* [fcntl.h](https://github.com/ranl/xv6-public/blob/master/fcntl.h) - files permission macros

## Programs
user-mode application which are being compiled into the filesystem of the xv6 system. when you launch xv6 these programs will be available, execute `ls` to see them. you can get a quick list of them by looking at the [Makefile](https://github.com/ranl/xv6-public/blob/master/Makefile#L159).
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


***

# Kernel
## Memory
* [asm.h](https://github.com/ranl/xv6-public/blob/master/asm.h) - assembler macros to create x86 memory segments
* [memlayout.h](https://github.com/ranl/xv6-public/blob/master/memlayout.h) - virtual memory related macros
* [mmu.h](https://github.com/ranl/xv6-public/blob/master/mmu.h) - virtual memory macros, registers flags macros, segmentation macros & tss srtucts
* [kalloc.c](https://github.com/ranl/xv6-public/blob/master/kalloc.c) - physical memory allocator
* [vm.c](https://github.com/ranl/xv6-public/blob/master/vm.c) - virtual memory implementation

## Interrupts
* [ioapic.c](https://github.com/ranl/xv6-public/blob/master/ioapic.c) - I/O Advanced Programmable Interrupt Controller implementation
* [lapic.c](https://github.com/ranl/xv6-public/blob/master/ioapic.c) - non-I/O interrupts handling
* [trapasm.S](https://github.com/ranl/xv6-public/blob/master/trapasm.S) - catch all interrupts handler `alltraps` and return from interrupts `trapret`
* [trap.c](https://github.com/ranl/xv6-public/blob/master/trap.c) - catch all interrupts handler (the continue of `trapasm.S`) & idt helper functions

## System Calls
* [syscall.h](https://github.com/ranl/xv6-public/blob/master/syscall.h) - system calls numbers
* [syscall.c](https://github.com/ranl/xv6-public/blob/master/syscall.c) - system calls table & helper functions
* [exec.c](https://github.com/ranl/xv6-public/blob/master/exec.c) - the `exec()` syscall
* [sysfile.c](https://github.com/ranl/xv6-public/blob/master/sysfile.c) - file-related syscalls
* [sysproc.c](https://github.com/ranl/xv6-public/blob/master/sysproc.c) - processes-related syscalls

## Files
* [file.c](https://github.com/ranl/xv6-public/blob/master/file.c) / [file.h](https://github.com/ranl/xv6-public/blob/master/file.h)- file descriptors table and read/write implementations
* [pipe.c](https://github.com/ranl/xv6-public/blob/master/pipe.c) - pipes implementation

## File System
* [fs.c](https://github.com/ranl/xv6-public/blob/master/fs.c) / [fs.h](https://github.com/ranl/xv6-public/blob/master/fs.h) - file system implementation

## Disk Operations
* [bio.c](https://github.com/ranl/xv6-public/blob/master/bio.c) / [buf.h](https://github.com/ranl/xv6-public/blob/master/buf.h) - disk block cache
* [log.c](https://github.com/ranl/xv6-public/blob/master/log.c) - disk log (journaling) implementation 
* [ide.c](https://github.com/ranl/xv6-public/blob/master/ide.c) - IDE driver
* [memide.c](https://github.com/ranl/xv6-public/blob/master/ide.c) - Fake memory IDE driver

## Boot

### Early stage boot
* [bootasm.S](https://github.com/ranl/xv6-public/blob/master/bootasm.S) - set 32bit mode and jump to C code
* [bootmain.c](https://github.com/ranl/xv6-public/blob/master/bootmain.c) - load the kernel from disk into memory and jump there

### Rest of the boot process
* [entry.S](https://github.com/ranl/xv6-public/blob/master/entry.S) - the kernel entry point initial paging settings and jump to `main()`
* [entryother.S](https://github.com/ranl/xv6-public/blob/master/entryother.S) - entry point for all the non-boot CPUs
* [main.c](https://github.com/ranl/xv6-public/blob/master/main.c) - the first kernel `main()` function
* [initcode.S](https://github.com/ranl/xv6-public/blob/master/initcode.S) - the kernel code which calls `exec()` to the first process (init)

## Processes
* [proc.c](https://github.com/ranl/xv6-public/blob/master/proc.c) / [proc.h](https://github.com/ranl/xv6-public/blob/master/proc.h) - processes related syscalls (`kill`, `sleep`, etc ...) and process scheduling implementation
* [swtch.S](https://github.com/ranl/xv6-public/blob/master/swtch.S) - the `swtch()` function implementation in ASM

## Synchronization
* [spinlock.c](https://github.com/ranl/xv6-public/blob/master/spinlock.c) / [spinlock.h](https://grepithub.com/ranl/xv6-public/blob/master/spinlock.h) - spinlock implementation

## Misc
* [x86.h](https://github.com/ranl/xv6-public/blob/master/x86.h) - x86 specific code in inline-asm & `trapframe` struct
* [console.c](https://github.com/ranl/xv6-public/blob/master/console.c) - user console
* [kbd.c](https://github.com/ranl/xv6-public/blob/master/kbd.c) / [kbd.h](https://github.com/ranl/xv6-public/blob/master/kbd.h) - keyboard driver
* [defs.h](https://github.com/ranl/xv6-public/blob/master/defs.h) - all public functions definitions
* [elf.h](https://github.com/ranl/xv6-public/blob/master/elf.h) - [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) structs
* [mp.c](https://github.com/ranl/xv6-public/blob/master/mp.c) / [mp.h](https://github.com/ranl/xv6-public/blob/master/mp.h) - multi-processing support
* [param.h](https://github.com/ranl/xv6-public/blob/master/param.h) - limits for the kernel structures
* [string.c](https://github.com/ranl/xv6-public/blob/master/string.c) - string manipulation functions for the kernel
* [types.h](https://github.com/ranl/xv6-public/blob/master/types.h) - misc `typedef`s for the user & kernel

## TBD - not sure / haven't used them yet
* [date.h](https://github.com/ranl/xv6-public/blob/master/date.h)
* [picirq.c](https://github.com/ranl/xv6-public/blob/master/picirq.c)
* [timer.c](https://github.com/ranl/xv6-public/blob/master/timer.c)
* [uart.c](https://github.com/ranl/xv6-public/blob/master/uart.c)
