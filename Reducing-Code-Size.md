## Determining Minimum Size of the Heap

In order to use `malloc, calloc, realloc` it is necessary to call `initHeap` located in `system.h`. This is typically done a single time at the beginning of your program. A typical example would be:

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
    if (!init_run)
    {
        init();
        init_run = true;
    }

    ...
}
```
This would create a 10,000 byte heap for the rest of the program to use. Any call to `malloc, calloc, realloc` will allocate a pointer somewhere in the memory region that `heap[10000]` occupies. If `initHeap` is called again, the new heap will be used and the previous one will be essentially forgotten about.

When the heap is initialized this way


Choosing the correct size for the heap is extremely important. 

## Shrinking Melee's Heap

## Compiler Optimization

## Function Size