# SET used inside a CONTEXT

In the redc context in %red.r we see

    set 'rc func [cmd [file! string! block!]][
		fail-try "Driver" [redc/main/with reform cmd]
		()]

within the context.

Why is the function rc being defined as

    set 'rc func [][] 

instead of as

    rc: func [][] 

Pekr explains: 
> 'set example is one trick you can use in REBOL. Normally, 
> when you enclose the function in the object/context, it is accessible 
> via a path notation, e.g. context/make-profilable. When you use 'set 
> aproach, it lives inside the context, but is exposed to the global 
> context, so you can call it directly, or something like that :-)


    universe: context [
        set 'countstars func [num][num * 10]
        countmoons: func [num][num * 10]
    ]

Now we can call countstars directly like this:

    countstars 3

but countmoons does not work this way, countmoons has to be called like
  
    universe/countmoons 3

