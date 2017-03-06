[Previous Section: Getting Started](https://github.com/sherman5/MeleeModdingLibrary/wiki/Getting-Started)

In this tutorial we will create a simple AI for SSBM. This provides a good example that incorporates most elements of the library and produces something semi-useful in the end.

To start we will create an AI that drops down from the re-spawn platform. This is pretty much the most basic move the AI could do, so it's a good introduction to this tutorial. 

Note that this AI will not do anything else. Our AI will completely overwrite the default cpu player, so if no moves were given to the AI nothing would happen at all.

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


[Next Section: Teching](https://github.com/sherman5/MeleeModdingLibrary/wiki/Teching)

