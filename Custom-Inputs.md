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

A `Move` is simply an array of timed inputs

## Controller State
