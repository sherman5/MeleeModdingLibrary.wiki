## Determining Minimum Size of the Heap

In order to use `malloc, calloc, or realloc` it is necessary to call `initHeap` located in `system.h`. This is typically done a single time at the beginning of your program. A typical example would be:

```
static char heap[10000];
static bool init_run = false;

void init()
{
    initHeap(heap, heap + sizeof(heap));
    ...
}

void _main()
{
    if (!init)
    {
        init();
        init_run = true;
    }

    ...
}
```

Choosing the correct size for the heap is extremely important. 

## Shrinking Melee's Heap

## Compiler Optimization

## Function Size