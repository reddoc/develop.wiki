(Gitter comment by Dockimbel 
jan. 30 2016 06:09)
For 64-bit support in Red, you need:

 1.   A 64-bit emitter for x64 and ARM64.
 2.   Add 64-bit integers and pointers to Red/System.
 3.   Change the values slot which is 128-bit currently to cop with 64-bit pointers.
 4.   64-bit executable file formats support.

1 & 4 parts would be trashed once we start working on Red 2.0, so I'm not sure it is worth investing time into that right now. 2 could be partially implemented before 1.0. 3 requires significant changes in the runtime code, and an elegant solution to handle both 32 and 64-bit models within the same codebase.