Notice that (almost) for each target in the Makefile we produce the following files:

1. `.d` - the target dependencies from the Makefile
1. `.sym` - contains the symbol table of the binary
1. `.asm` - contains the actual `C` code of the binary with an additional annotations of assembly code
1. `.o` - the compiled pre-linked file

While now this might look not important, it could be very helpful in the future so keep it in mind.

# Take A Look At The Files

```
# Compile the cat user mode program
cd ~/xv6-public
make clean
make _cat
# poke around and see all the files that were generated
ls cat*
vim cat.asm
vim cat.d
vim cat.sym
objdump -x cat.o|less
```

# Try To Use The Files

1. Can you figure out which address will the `read()` syscall will be located?
1. Which functions will call the `write()` system call directly?
1. How many symbols do we have in the symbol table?