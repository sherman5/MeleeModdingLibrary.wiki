# Debugging Strategies

# Common Errors

## Initialize Non-Static Global Variables

```
int global_array[100];

void _main() {...}
```

Forgetting to initialize non-static global variables can cause diabolical bugs. In the above example, the compiler does not treat `global_array` as if its size is `100 * sizeof(int)`. The end result is that `wiimake` still puts this variables at an address, but thinks it is only 4 bytes long. Any number of things could be adjacent in the executable, which means that something like `global_array[50] = 10;` could potentially overwrite lines of code or other variables in your code. This can be extraordinarily hard to debug, unless you realize this is the source of the mistake.

`static` global variables don't seem to have this problem, but as a precaution it is probably a good idea to initialize all of your variables.

## Calling Logic.action Clears AI

Whenever a `Logic` struct that has been passed to the AI with `addLogic` is triggered, it clears the AI of all logic and moves. This can be easy to forget and is the source of many errors when using AI. 

## Add INDEFINITE Move Directly from Logic

Related to the previous 

## Functions in Logic with `float` Parameters

