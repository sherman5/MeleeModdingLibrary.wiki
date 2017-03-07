![Example](https://github.com/sherman5/MeleeModdingLibrary/blob/master/wiki/unit_test.png)

[unit_test.h](https://github.com/sherman5/MeleeModdingLibrary/blob/master/tests/testMath.c) provides a simple framework for running unit tests. [This](https://github.com/sherman5/MeleeModdingLibrary/blob/master/tests/testMath.c) is an example of how `math.h` is tested. The basic structure looks like:

```
#include <unit_test.h>
#include <system.h>
#include <math.h>
#include <string.h>

static bool init_run = false;
static bool tests_run = false;
static char heap[13000];

static void init(void)
{
    initHeap(heap, heap + sizeof(heap));
}

UNIT_TEST;
static void test(void)
{
    ...
    END_TEST;
}

void _main(void)
{
    if (!init_run) { init(); init_run = true;}

    if (!tests_run) { test(); tests_run = true;}
}
```