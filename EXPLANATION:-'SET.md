# SET used inside a CONTEXT

In the redc context in %red.r we see

    set 'rc func [cmd [file! string! block!]][
		fail-try "Driver" [redc/main/with reform cmd]
		()]

within the context.

Why is the function rc being defined as
set 'rc func [][] 
instead of as
make-profilable: func [][] 


Pekr explains: "
'set example is one trick you can use in REBOL. Normally, 
when you enclose the function in the object/context, it is accessible 
via a path notation, e.g. context/make-profilable. When you use 'set 
aproach, it lives inside the context, but is exposed to the global 
context, so you can call it directly, or something like that :-)
"

  universe: context [
    set 'spees func [num][num * 10]
    cake: func [num][num * 10]
  ]
  spees 3

but cake does not work, cake has to be called like
  
universe/cake 3