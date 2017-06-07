(Gitter comment by Dockimbel jan. 30 2016 06:09)

> For 64-bit support in Red, you need:
>
> 1.   A 64-bit emitter for x64 and ARM64.
> 2.   Add 64-bit integers and pointers to Red/System.
> 3.   Change the values slot which is 128-bit currently to cop with 64-bit pointers.
> 4.   64-bit executable file formats support.
>
> 1 & 4 parts would be trashed once we start working on Red 2.0, 
> so I'm not sure it is worth investing time into that right now. 
> 
> 2 could be partially implemented before 1.0. 
>
> 3 requires significant changes in the runtime code, and an 
> elegant solution to handle both 32 and 64-bit models within the same codebase.

## Trashed?

So far so good.

Why would parts 1 and 4 need to be trashed? Well, because the code will be build and work together in a different way, so the code made will distract and confuse when making Red 2.0. 

On the other hand the generated executable code will be build from the same set of assembler code and consist of the same bytecode. So knowing what these are is usefull at all times. 

### Goals

    * Knowing the differences between 32 and 64 bit code 
    * Knowing about the differences between Linux, FreeBSD, Haiku and others
    * imagine / come up with the elegant solution mentioned above.

### Interrupt information

32 bit systems have 

    int 80h 

Int stands for interrupt

In Linux 32 int 80h is calling the interrupt, in 64 bit there is an assembler command 

    syscall

### Interesting links

32 and 64 references

* [asm references](http://ref.x86asm.net/#Implementations)

Linux 64 bit

* [Video Linux 64 bit](https://www.youtube.com/watch?v=mB79rNrpOhg)

Haiku

* [Haiku syscall](https://www.haiku-os.org/documents/dev/system_calls/)

Hello World 64 bit

https://thebrownnotebook.wordpress.com/2009/10/27/native-64-bit-hello-world-with-nasm-on-freebsd/

Blog on 64 bit assembler programming

[Say hello to x64](http://0xax.blogspot.nl/2014/08/say-hello-to-x64-assembly-part-1.html)

# Nasm, Netwide Assembler and Yasm 

* [NASM](http://www.nasm.us/) 
* [Yasm](http://yasm.tortall.net/) (It is free to think up your own acronym, I like Y is Yes and N is No)
