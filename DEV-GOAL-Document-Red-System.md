# Document the workings of Red/System.

The Red/System documentation for how the Red/System language is to be used is very good.
It can be found via the red-lang.org homepage on the documentation page.

This is to describe 

a. how the Red/System inner working is accomplished.

b. how the Red/System code handles creating system code for the different supported operating systems

## Red / System

Red/System is a DSL or Domain Specific Language of the Red programming language.

Red/System is the low level language, in that sense we compare it to the level C operates upon. 

Red code is compiled to Red/System code. 

Where the Red files have extension .red, we use .reds as extension for Red/System files.

Red/System takes care of generating bytecode for the various supported platforms. One important reason to document Red/System is to understand how this works so in future support can be extended to other platforms as well as support of 64 bit. 

### Startpoint of Red/System

Because Red is not yet bootstrapped, the toolchain of Red/System also consists of REBOL scripts.

Former startpoint of Red/System compilation is the rsc.r script. But this script now has been deprecated and only kept for convenient integration in other REBOL apps. 

Compilation must now start with %red.r too.

So the other scripts in the system directory are:
* compiler.r
* config.r
* emitter.r
* linker.r
* loader.r



 