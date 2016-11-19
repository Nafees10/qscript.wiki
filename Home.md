#Welcome to the qscript wiki!  
This wiki will guide you on how to use QScript.  
##What file does what?
First, you need to know what each of the file in this repo is for. We will only consider the `*.d` files, the other files are just the project files.  
###compiler.d  
This contains the QScript compiler, to compile from QScript to byte-code, and nearly all the functions that the compiler needs to function. Some of the functions are in `misc.d`.  
You don't need to `import` this file into your project, you won't be directly using it.  
###lists.d  
This file contains 2 classes: `Tlist` and `Tqstack`. You might find `Tlist` useful, aside from QScript. It's what I use instead of dynamic arrays, when the length of the dynamic array has to change a lot at runtime. `Tqstack` is not used by QScript, and is untested, but it lives there.  
You don't need to `import` this file into your project, you won't be directly using it. But you might find it useful for any other project?  
###misc.d  
It contains misc. functions (as the name suggests). Most of the functions are no longer used, and can be commented out.  
You don't need to `import` this file into your project, you won't be directly using it.  
###qscript.d  
This is where magic happens and the QScript scripts are run. It contains:  
+ Tqvar - This is a union that QScript uses to store all the data related to the scripts. Since there is no defined data type in QScript, I use a union. All functions that you add to QScript should take arguments in Tqvar[] and retur in Tqvar.  
+ Tqscript - This is the class that contains the interpreter, and all the basic functions for the scripts.  
To use QScript, this file must be imported, using `import qscript;`.  

___
##Using QScript  
There is a file name `main.d` in the same directory as all the files listed above. That file demonstrates how to:  
1 Add new functions to QScript  
2 Execute scripts using QScript  