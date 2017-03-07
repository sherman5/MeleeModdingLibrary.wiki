If you want to be able to use moves that are not included in [moves.h](https://sherman5.github.io/MeleeModdingLibrary/moves_8h.html), you need to understand the input system that `moves.h` uses. It was designed to be the most efficient way to represent a series of input. There are two structs that are at the core of the input system:

```
typedef struct
{
    u16 controller;
    s8 frameOffset;
    u8 flags;

} RawInput;

typedef struct
{
    RawInput* inputs;
    u32 size;

} Move;
```

A `Move` is simply an array of timed inputs. The only reason it is it's own struct is for the size field. Using `sizeof(inputs) / sizeof(inputs[0])` isn't reliable.

`RawInput` is essentially just a frame and a controller state. 16 bits is enough to represent the controller state - see [controller.h]() for details. There are helpful macros to create a controller state coming from both `controller.h` and `moves.h`. Essentially, the 3 components are `button | stick | angle`. Here the options for each:

button = `A_BUTTON, B_BUTTON, X_BUTTON, Z_BUTTON, L_BUTTON, START_BUTTON, DPAD_UP, DPAD_DOWN, DPAD_LEFT,  
    DPAD_RIGHT, CSTICK_UP, CSTICK_DOWN, CSTICK_LEFT, CSTICK_RIGHT`

stick = `TILT_STICK, FULL_STICK`

for angle you can use `STICK_ANGLE(x)` where `x` is in [0, 360].

## Controller State
