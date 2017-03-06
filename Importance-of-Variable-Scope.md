```
char global_array[100];
static char global_array_static[100];

void foo()
{
    char local_array[100];
}
```
Variable scope is especially important to understand when injecting code into SSBM.
[ref](https://www.tutorialspoint.com/cprogramming/c_scope_rules.htm)