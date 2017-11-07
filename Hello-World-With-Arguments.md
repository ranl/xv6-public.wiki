`hello_world()` at the moment is pretty useless, let's improve it a bit to the following

```
void hello_world(char** str, int c);
```

`hello_world` will receive from the user:
* NULL-terminated string from the user `str`
* an positive int `c`

`hello_world` will print `str` `c` times into the console.