#Welcome to the qscript wiki!#  
This will guide you on how to use QScript, and the awesome misc. code & classes that come with it.  
This page will tell you how to build QScript so you can use it.
##Building QScript##  
1. Open a terminal, and type the following (only for Linux):
        cd ~
        git clone https://github.com/Nafees10/qscript
        cd qscript/qscript
        dmd -m32 -fPIC -shared main.d lists.d misc.d qcompiler.d qscript.d -oflibqscript.so
WORK IN PROGRESS
        