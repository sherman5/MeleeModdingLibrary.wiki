## Is the PAL version of the game supported?

Not yet, but this is a high priority.

## How does the version system work?

The version is of the form x.y.z

z changes every time a bug is fixed or the code is updated  
y changes every time a new feature is added (resets z to 0)  
x changes whenever backwards compatibility is broken (reset y, z to 0)

This means that code written for `1.x.*` will work when linked against `1.y.*` for any `y >= x`, but `1.*.*` is not compatible with `2.*.*`

In order to check the version of the library, include `version.h` and use the macros `MML_VERSION_MAJOR`, `MML_VERSION_MINOR`, and `MML_VERSION_REVISION` to get the full version (i.e. `MAJOR.MINOR.REVISION`).

You can also use `MML_VERSION_CHECK(major, minor)` to get a true/false of whether or not the version of the library *linked* is up to date. Note this is evaluated at runtime, not compile time. 

## How do I report bugs in the library?

## Why not use the libraries that come with devkitPPC?

It is possible to use these libraries *in theory*, but in practice this may result in unnecessarily large code - making it difficult to inject in the small amount of space available. The most important thing about writing mods for SSBM is code size, not accuracy or speed. `libmml` was written with this in mind. The speed and accuracy of the code in `libmml` is acceptable, and the code size is optimized as much as it can be (at least that is the primary goal).