#Welcome to the qscript wiki!  
This wiki guide you on how to use QScript, and the awesome misc. code & classes that come with it.  
This page will guide you through building & loading the QScript library.
##Building QScript  
Open a terminal, and type the following (only for Linux) one by one:  
`cd ~`  
`git clone https://github.com/Nafees10/qscript`  
`cd qscript/qscript`  
`dmd -m32 -fPIC -shared main.d lists.d misc.d qcompiler.d qscript.d -oflibqscript.so`  
This will create a file named `libqscript.so` in the current directory. This is the shared library (`SO`) a program needs to run QScript scripts.
___
##Loading QScript  
First, you need to make sure that `libqscript.so` is found by your program. So, lets put it in `/lib`. That is the folder where Linux searches for shared libraries when a program has to load one. You will need to use `sudo` on an admin account to copy there. You don't need to write a _wrapper_ yourself, I have already written one, it's located in `~/qscript/test/qloader.d`. That file contains:  
1. Tqloader - It's a `class` that loads QScript library, and lets you access it's functions.  
2. Tqvar - It's a `union` that QScript uses to store data. It can either be a `double`, `string`, or `array of Tqvar`.  
  
Include `qloader.d` in your project, and put `import qloader;` somewhere, now you can use QScript.  
You have successfully loaded QScript into your program.  
___
##Using QScript  
Using QScript and getting familiarized with it's functions is not difficult at all. I've written a sample program, that loads QScript, adds a `caller function`, adds it's own functions to QScript, then executes a script. The program is located in `~/qscript/test/main.d`. Despite that it is doing a lot of work, it's no more than 56 lines of code!