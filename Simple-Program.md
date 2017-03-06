[Previous Section: Getting Started](https://github.com/sherman5/MeleeModdingLibrary/wiki/Getting-Started)

## Overview

In this tutorial we will create a simple AI for SSBM. This provides a good example that incorporates most elements of the library and produces something semi-useful in the end.

To start we will create an AI that drops down from the re-spawn platform. This is pretty much the most basic move the AI could do, so it's a good introduction to this tutorial. 

Note that this AI will not do anything else. Our AI will completely overwrite the default cpu player, so if no moves were given to the AI nothing would happen at all.

## Background Knowledge

It is extremely important to understand [variable scope](https://github.com/sherman5/MeleeModdingLibrary/wiki/Importance%20of%20Variable%20Scope) and [the static keyword](http://stackoverflow.com/a/572559).

[Function Pointers](http://www.cprogramming.com/tutorial/function-pointers.html)

[Unions](https://www.tutorialspoint.com/cprogramming/c_unions.htm) 

## Basic Structure

First step is to create a file called `SimpleProgram.c`. This will be the source file that contains `_main()` (equivalent to `main` in a normal C program - [see FAQ](https://github.com/sherman5/MeleeModdingLibrary/wiki/FAQ#why-use-_main-instead-of-main)). The basic structure of this file looks like:

```
static bool init_run = false;

static void init()
{
    ...
}

void _main()
{
    if (!init_run) { init(); }

    ...
}
```

Most of the mods you ever create will start with this basic structure. Initialization is primarily used for creating the heap, but there could be many other things that need to be done the first time `_main` is called. In our case we just need to initialize the heap. Our initialization function will be:

```
#include <mml/system.h>
#include <mml/gctypes.h>

static char heap[2000];
static bool init_run = false;

static void init()
{
    initHeap(heap, heap + sizeof(heap));
    init_run = true;
}
```

[initHeap](https://sherman5.github.io/MeleeModdingLibrary/system_8h.html#a8848565f840ad3ae3483237a47a92ca3) takes a pointer to the lower and uppper limit of the heap. There are [several ways](https://github.com/sherman5/MeleeModdingLibrary/wiki/Reducing%20Code%20Size#shrinking-melees-heap) of reserving enough space for your heap, but the simplest is just to declare your own variable in the global scope. In this case, `heap` is 2000 bytes long and we pass a pointer to the beginning and end of `heap` to the `initHeap` function. Now any calls to [malloc, calloc or realloc](https://sherman5.github.io/MeleeModdingLibrary/system_8h.html#a7ac38fce3243a7dcf448301ee9ffd392) will allocate space in this region. 

Even if you never call `malloc` there are a few functions in the library that call `malloc`. If you ever call one of these [functions](https://sherman5.github.io/MeleeModdingLibrary/group___calls_malloc.html) you will need to initialize the heap first.

## Declaring the AI

We want the [AI](https://sherman5.github.io/MeleeModdingLibrary/ai_8h.html#struct_a_i) to live in the global scope, otherwise the AI would not be able to "remember" information from previous frames and would have to make an independent decision every frame. The declaration looks like:

```
#include <mml/ai.h>

static AI cpuPlayer = INIT_AI(2, FALCO | FOX | MARTH | FALCON);
```

The [INIT_AI](https://sherman5.github.io/MeleeModdingLibrary/ai_8h.html#a729554879315733b3760b7e5e2927495) macro allows for simple initialization. In this case, our AI will play as port 2 and only use characters Falco, Fox, Marth, and Falcon. If the game is loaded with one of these characters on a legal stage, the AI will take over.

## Adding Logic

This is the core mechanism by which the AI makes decisions. By design, the library wraps up all functionality required to make an AI, but the user still needs to provide the rules by which the AI makes decisions. A [Logic]() struct is a simple way to encode if-then logic. Our example looks like:

```
static Logic respawnLogic = 
{
    {&actionStateEq, .arg1.u = 2, .arg2.u = _AS_RebirthWait},
    {&addMove, .arg1.p = &cpuPlayer, .arg2.p = &_mv_shortHop}
};
```

In order to understand that, let's break down what exactly is in a `Logic` struct.

```
typedef struct
{
    FunctionCall condition;
    FunctionCall action;

} Logic;
```

This is the definition of the struct. Don't worry about the specifics of what a `FunctionCall` is yet. Basically, `Logic` is a struct that encodes if-then logic. `condition` is a call to a function that returns a `bool` value. `action` is a call to a function that happens if `condition` is true. Basically this is equivalent to the statement:

```
if (condition())
{
    action()
}
```

However, encoding that in a struct provides much more flexibility and much smaller code.

The definition of `FunctionCall` is:

```
typedef struct
{
    void* function;
    FunctionArg arg1;
    FunctionArg arg2;
    
} FunctionCall;
```

Basically, it is a [function pointer](http://www.cprogramming.com/tutorial/function-pointers.html) along with 2 arguments. `FunctionArg` is a [union](https://www.tutorialspoint.com/cprogramming/c_unions.htm) of 32-bit data types that allows for multiple different data types to be the argument of a function.

```
typedef union
{
    u32 u;
    s32 s;
    f32 f;
    void* p;

} FunctionArg
```

Now that we know what is in a `Logic` struct, let's re-examine our example:

```
static Logic respawnLogic = 
{
    {&actionStateEq, .arg1.u = 2, .arg2.u = _AS_RebirthWait},
    {&addMove, .arg1.p = &cpuPlayer, .arg2.p = &_mv_shortHop}
};
```

The `condition` function of `respawnLogic` checks if the action state of player 2 is equal to `RebirthWait` (aka waiting on the platform). The `action` function of `respawnLogic` adds the move "short hop" to the `cpuPlayer`.

This means that every frame the following if-then statement is called:

```
if (actionStateEq(2, _AS_RebirthWait))
{
    addMove(&cpuPlayer, &_mv_shortHop);
}
```

## AI structure

The basic structure of any program that uses an `AI` is:

```
static void init()
{
    ...
}

static void loadDefaultLogic()
{
    ...
}

void _main()
{
    if (!init_run) { init(); }

    if (needLogic(&cpuPlayer)) { loadDefaultLogic(); }

    updateAI(&cpuPlayer);
}
```










[Next Section: Teching](https://github.com/sherman5/MeleeModdingLibrary/wiki/Teching)

