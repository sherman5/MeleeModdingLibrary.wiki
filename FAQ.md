## Is the PAL version of the game supported?

Not yet, but this is a high priority.

## How does the version system work?

The version is of the form x.y.z

z changes every time a bug is fixed or the code is updated  
y changes every time a new feature is added (resets z to 0)  
x changes whenever backwards compatibility is broken (reset y, z to 0)

## How do I report bugs in the library?

## Why not use the libraries that come with devkitPPC?

It is possible to use these libraries *in theory*, but in practice this may result in unnecessarily large code - making it difficult to inject in the small amount of space available. The most important thing about writing mods for SSBM is code size, not accuracy or speed. `libmml` was written with this in mind. The speed and accuracy of the code in `libmml` is acceptable, and the code size is optimized as much as it can be (at least that is the primary goal).