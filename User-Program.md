To get a bit more familiar with xv6 let's implement our own first user-mode program.
As tradition mandates we will implement a program that will echo the string "hello world" to the terminal!

### 1. `hello_world.c`

Lets create a template file with the common boilerplate

```
cd ~/xv6-public
cat <<EOF > hello_world.c
#include "types.h"
#include "stat.h"
#include "user.h"

int
main(int argc, char *argv[])
{
  // YOUR CODE WILL GO HERE
  exit();
}

EOF
```

Add the new application to the `Makefile` (If you are not sure how to do this try to grep for `cat` and see how it's defined).

Run `make` to see if you get any compilation errors.

```
ubuntu@ip-172-31-17-76:~/xv6-public$ file hello_world.o                                                                                                                 
hello_world.o: ELF 32-bit LSB relocatable, Intel 80386, version 1 (SYSV), not stripped                                                                                  
ubuntu@ip-172-31-17-76:~/xv6-public$
```

### 2. Print hello world

Use our own implementation of [printf](https://github.com/ranl/xv6-public/blob/master/printf.c#L38-L40) in order to print the `"hello wolrd\n"` string. (this is not the same printf you are familiar from C. do not include `<stdio.h>`, this will not work...)

### 3. Run it

Compile and run xv6 by executing `xv6` inside the `~/xv6-public` repo and test your `hello_world` program

### 4. Bonus questions

1. Look at the magical `hello_world.asm` file, can you identify the `fork()` syscall user-mode implementation?
1. What does the `user.h` header file has to do with this? Is `fork()` implemented in C or asm? :confused:

If you couldn't answer those questions no worries, we will cover them today.