Like every other lang on this planet, QScript also has loops and if statements. Both are kept _very_ simple. There is no such thing as else in QScript, just if. Loops are also very simple.  
##if  
In QScript, if is more like a function than a statement, it takes one argument, that is either 1, or anything aside from 1 (usually 0). Unlike all other functions, the if function doesn't require a semicolon at the end, but it is ok if you do it. The if function is expected to be followed by a pair of curly brackets `{}`, which contain the stuff that's to be executed conditionally.  
If if receives 1, it'll execute what's in the following curly brackets, otherwise, it jumps to the end of those curly brackets.   
`main{`  
`  new (a);`  
`  a = qread();//lets assume qread takes input from user`  
`  if (a == "some-password"){`  
`    qwrite("correct!");`  
`  }`  
`}`  
___
##loop  
In QScript, any code-block (block is code that is inside `{` & `}`) that follows the keyword `loop` is executed till the function `break()` is called. Below, I'm using a loop to write numbers 0-99 on the terminal/console:  
`main{`  
	`new(i);`  
	`i = 0;`  
	`loop{`  
		`if (i>=100){`  
			`break();//As soon as this is called, the interpreter jumps out of the loop`  
		`}`  
		`qwrite(string(i),"\n");`  
		`i = i + 1;`  
	`}`  
`}`  