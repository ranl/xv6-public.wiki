# Intro

Look at one of the user-mode application in xv6, for example [`rm.c`](https://github.com/ranl/xv6-public/blob/master/rm.c) (or any other for that matter).

The prototype of the function of the main function is `int main(int argc, char *argv[])`, but we never return from `main()`... meaning we never call the `return` C keyword..

This is strange don't you think? when come to think of it, if we return from main where will we return??

### 1. try to return from main

Change the `hello_world.c` program to `return 0` and remove the `exit()` function. compile xv6 and use run `hello_world`, what do you see?

### 2. fix it...?

Can you understand what is the problem and how to fix it? ;)
