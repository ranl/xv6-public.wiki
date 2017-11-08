# Hello World

To get a bit more familiar with xv6 let's implement our own first user-mode program.
As tradition mandates we will implement a program that will echo the string "hello world" to the terminal!

### 1. `hello_world.c`

Let create a template file with the common boilerplate

```
cat <<EOF > hello_world.c
#include "types.h"
#include "stat.h"
#include "user.h"

int
main(int argc, char *argv[])
{
  // YOUR CODE WILL GO HERE
}

EOF
```