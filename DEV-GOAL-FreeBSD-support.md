Add documentation / Comments / Suggestions

Goal: Maintain and Expand the support for the FreeBSD operating system.

## Situation 1:
### Cross Compilation to FreeBSD is broken.

Compiling from Win to FreeBSD results in a (pre-)compilation error message

    Compiling to native code...
    *** Compilation Error: #export directive requires a library compilation mode
    *** in file: %start.reds
    *** at line: 67
    *** near: [
        #export [environ __progname]
    ]

So I compiled using -dlib as well and that resulted

    Target: FreeBSD
    Compiling to native code...
    *** Compilation Error: missing #export directive for library production
    *** in file: %utils/preprocessor.r
    *** at line: 1
    *** near: []

but given the comment in start.reds

	;; The FreeBSD libc expects these symbols to be present. They're usually provided by %crt1.o.
	environ: as struct! [item [c-string!]] 0
	__progname: as c-string! 0
	#export [environ __progname]

we can easily see that it is just a 'hook' expected to be present by FreeBSD, it is not meant to become a complete library.

* A link describing a similar issue about [__progname environ](https://forums.freebsd.org/threads/52488/) that must be present perhaps makes this clear.

* and one describing creating a toolchain for Crosscompiling from Linux (which off course uses gnu gcc)
[gcc xcompile toolchain Linux](https://linux-tips.com/t/how-to-build-a-freebsd-toolchain-for-linux/288)

* Another one [here](http://marcelog.github.io/articles/cross_freebsd_compiler_in_linux.html).

So in this case, what are the possible solutions?

* Circumvent the #export directive, create an alternative #hook or #fbsdhook or #freebsdhook
* Set the job/type temporarily to something different then 'exe and afterwards repair
* Introduce another variable to skip the test if it is coming from this line

* Other suggestions?

My preferred solution would be to save the job/type and change it and afterwards reset to what it was originally. This way only start.reds will have to be adapted. For this to work the job/type must be available in start.reds

But wait a moment! This error is a precompiler error! So job/type will not be possible to set and reset in the code around the #export precompiler directive because those will be preproccessed?!
Perhaps an extra precompiler directive #setjobtype ?

Keep in mind. Changes are preferred to be a) small b) consist of independend code, so merging will be as easy as possible.
