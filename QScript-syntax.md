Most of the syntax of QScript is inherited from C, but it's kinda different.  
##Functions  
In QScript, the script is divided into different functions. There is one function, from which the execution starts. It isn't necessary that execution always starts from the function named `main`, it's up to the program that uses QScript to decide what that function should be named, but I recommend that it be named `main`. This is how you declare functions:  
`functionName{`  
`  //function body here`  
`}`  
A script can declare more than one function (obviously).  
___
##Calling functions  
In QScript, you call functions just like in every (almost) other (programming) language on the planet. Like this:   
`function_to_call(argument1, argument2);`  
You can call functions from the script too. For example:  
`main{`  
`  functionName();`  
`}`  
`functionName{`  
`  //function body here`  
`}`  
___
##Receiving arguments and returning result  
QScript (like every other lang) lets you receive arguments, and return a result from a function.  
`main{`  
	`qwrite(functionName("Hello ","World!"));`  
`}`  
  
`functionName{`  
	`result = args[0]~args[1];`  
`} `  
All the arguments that a function receives are put in the `args` array, and result is expected to be in the variable `result`.  
P.S: The variables `args` and `result` don't need to be initialized with the `new` function!
___
##Arrays  
Same applies for arrays, the same C syntax. `arrayName[index]`.
___
With this, you now know QScript's syntax.