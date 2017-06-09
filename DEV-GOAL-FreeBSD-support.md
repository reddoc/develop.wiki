Add documentation / Comments / Suggestions

Goal: Maintain and Expand the support for the FreeBSD operating system.

## Situation 1:
### Cross Compilation to FreeBSD is broken.

The testscript to be compiled is called fbsd-hw.red and it only consists of two lines

    Red []
    print "Hello World!"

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

### First test
The code in system/compiler.r in process-export is commented

    ;			if job/type = 'exe [
    ;				throw-error "#export directive requires a library compilation mode"
    ;			]

Then the testscript is compiled from the sources:

    REBOL/View 2.7.8.3.1 1-Jan-2011
    Copyright 2000-2011 REBOL Technologies.  All rights reserved.
    REBOL is a trademark of REBOL Technologies. WWW.REBOL.COM
    >> cd red-master
    == %/C/../red-master/
    >> do %red.r
    == none
    >> rc "-c -t FreeBSD %../script/fbsd-hw.red"
    -=== Red Compiler 0.6.2 ===-
    Compiling C:\..\script\fbsd-hw.red ...
    ...compilation time : 1378 ms
    Target: FreeBSD
    Compiling to native code...
    *** Compilation Error: undefined symbol: red/clipboard/read
    *** in file: %environment/routines.red
    *** in function: exec/read-clipboard
    *** at line: 1
    *** near: [clipboard/read]
    >>

So that would be the very next problem we'd have to tackle. Take things down step by step to see if we can get it to compile.

Okay, so we see an implemented version of clipboard for Windows and MacOSX in runtime/clipboard.reds
For Linux and BSD the switch goes for #default which is left empty.

__Must we conclude that compiling for Linux will also fail?__

Probably yes.

So what is to be done here? As only getting the script to compile is the important part here, we can create a stub function for the time being. (I tried to find some documentation for clipboard, but the most implementations seem to be connected to the X windows system, and as I am interested more in TrueOS, based on FreeBSD, myself and that uses Lumina based on an own version of qt, I just suppose to me that is not relevant, so it will become a project of its own)

For now create a stub is the next step..
or first we just bluntly comment out the clipboard function definitions in environment/routines.red

    ;-- Temporary definition --
    ;read-clipboard: routine [][
    ;	stack/set-last clipboard/read
    ;]
    ;write-clipboard: routine [data [string!]][
    ;	logic/box clipboard/write as red-value! data
    ;]

That should solve this issue too. Let's test this!

    >> rc "-c -t FreeBSD %../script/fbsd-hw.red"
    -=== Red Compiler 0.6.2 ===-
    Compiling C:\..\script\fbsd-hw.red ...
    ...compilation time : 1424 ms
    Target: FreeBSD
    Compiling to native code...
    *** Compilation Error: invalid path value: image/encode
    *** in file: %environment/codecs/png.red
    *** in function: exec/ctx249~encode
    *** at line: 1
    *** near: [as cell! image/encode img where IMAGE_PNG]
    >>

Well do I suspect there is no png codec now?
How many of these missing items will we encounter?

Essentially we are processing all includes from boot.red here

    if any [not config/dev-mode? config/libRedRT?][
    	#include %environment/datatypes.red
    	#include %environment/actions.red
    	#include %environment/natives.red
    	#include %environment/routines.red
    	#include %environment/scalars.red
    	#include %environment/colors.red
    	#include %environment/functions.red
    	#include %environment/system.red
    	#include %environment/lexer.red
    	#include %environment/operators.red
    	#register-intrinsics
    	#include %environment/codecs/png.red
    	#include %environment/codecs/jpeg.red
    	#include %environment/codecs/bmp.red
    	#include %environment/codecs/gif.red
    	#include %environment/reactivity.red				;-- requires SET intrinsic
    	#include %utils/preprocessor.r
    	;-- temporary code --
    	#if not find [Windows MacOSX] config/OS [
    		unset [event! image!]
   	]

We did the include routines.red before and now we are at the png.red, so we need to check the out the other codecs too! For they are likely to include the same kind of code there is in png.red

    #if OS <> 'Linux [
        stack/set-last as cell! image/encode img where IMAGE_PNG
    ]

(Also for decode function). And yes the other files jpeg.red, bmp.red, gif.red all have the same construction.

So these probably should be expanded with not equal to FreeBSD as well, but beware of the special syntax of the #if being a compiler directive. A better way would be to make the image/encode path a valid path. This is a task for later. 

    #if OS <> 'Linux [
        #if OS <> 'FreeBSD [
            stack/set-last as cell! image/encode img where IMAGE_GIF
        ]
    ]

Ugly, yes. Will it work? NO? Use #switch in such cases.

    #switch OS [
        Linux   []                  ; in #switch it is not 'Linux like in the #if !!
        FreeBSD []
        #default [
            stack/set-last as cell! image/encode img where IMAGE_GIF
        ]
    ]

So then better to not include from boot.red? No, because we will miss the definitions we needed for compiling even though we actually do not use them for now.

Another option is possibly just to keep everything and then we see the OS-image definition missing. The OS-image is coming for Windows from platform/image-gdiplus.reds and for MacOS it comes from platform/image-quartz.reds. These files are included from the runtime/red.reds file.

	;--------------------------------------------
	;-- Import OS dependent image functions
	;-- load-image: func [								;-- return handle
	;-- 	filename [c-string!]
	;-- 	return:  [integer!]
	;-- ]
	;--------------------------------------------
	#switch OS [
		Windows  [#include %platform/image-gdiplus.reds]
		Syllable []
		MacOSX	 [#include %platform/image-quartz.reds]
		FreeBSD  []
		#default []
	]

In the end there obviously have to be definition files added for the missing operating systems. (As Syllable development has now been completely aborted, I suggest this target to be moved to the archives, keeping around for educational purposes).

We might be able to escape for our compile goal with copying the line to include the quartz variant from MacOS? No because that would need some .framework files from macOSX to be present. So here we must make a temporary stub file. 

Working name for now image-lumina.reds. Needed stub functions used in image.reds are

* lock-bitmap
* get-data
* unlock-bitmap
* make-image
* set-pixel
* get-pixel
* height?
* width?
* resize
* load-binary
* load-image
* delete
* encode
* clone

On second thought, that might not be true... the import is just a declaration of how to call a function from the library. As long as we do not actually use the functionality in our program, the compiled program will not try to call the routine from the library, right? So copying the line should work after all. 

But in the long run there must be a specific file to suit the needs for FreeBSD, perhaps one especially for TrueOS/Lumina-desktop.

For now the solution is first to compile using the #switch and worry later about creating the stub.

And we finally get a result in the compile

    REBOL/View 2.7.8.3.1 1-Jan-2011
    Copyright 2000-2011 REBOL Technologies.  All rights reserved.
    REBOL is a trademark of REBOL Technologies. WWW.REBOL.COM
    >> cd red-master
    == %/C/../red-master/
    >> do %red.r
    == none
    >> rc "-c -t FreeBSD %../script/fbsd-hw.red"
    -=== Red Compiler 0.6.2 ===-
    Compiling C:\..\script\fbsd-hw.red ...
    ...compilation time : 1324 ms
    Target: FreeBSD
    Compiling to native code...
    ...compilation time : 34740 ms
    ...linking time     : 335 ms
    ...output file size : 531580 bytes
    ...output file      : C:\..\red-master\fbsd-hw
    >>

Now 'only' a test on FreeBSD is to be done! Probably the hardest part yet ;-)

I tested on my VM and it said:

   ELF interpreter /usr/libexec/ld-elf.so.1 not found, error 8
   Abort

This has to do with me installing a 64 bit version of TrueOS in my VM!

Most users will nowadays choose to install a 64 bit OS on their system. Having 32 bit executables requires the user of the created programs to install 32 bit libraries on their systems. This is not always trivial or to be done by the avarage user. I would thus very welcome to create 64 bit executables from Red soon. So everybody now focus on 64 bit support for Red!! ;-)

And on to the next challenge!

### Keep in mind. 
Changes are preferred to be a) small b) consist of independend code, so merging will be as easy as possible.
