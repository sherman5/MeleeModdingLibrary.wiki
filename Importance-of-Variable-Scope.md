For a general overview of variable scope in C, see [C Scpoe Rules](https://www.tutorialspoint.com/cprogramming/c_scope_rules.htm). Variable scope is especially important to understand when injecting code into SSBM, because scope means more in this context than in a typical program.

```
char global_array[100];
static char global_array_static[100];

void foo()
{
    char local_array[100];
}
```

Each of these 3 arrays are 100 bytes, but they exist in different places in memory. `local_array` is created on the stack when `foo` is called, and as such it is destroyed when it goes out of scope after `foo` returns.