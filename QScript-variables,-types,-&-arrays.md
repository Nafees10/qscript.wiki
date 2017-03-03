## Variables
In QScript, variables have no _defined_ type, it can either be an array, a string, or a 
double (floating point number). Before a variable can be used, it has to be _initialized_ 
using the `new` function. For example, if we want these variables: `a`, `b`, and `c`:  

	new(a,b,c);

or:  

	new(a);
	new(b);
	new(c);

After a variable has been initialized, it can be assigned a value:

	new(a);
	a = "Hello World!";

and to use/retrieve it's value:  

	new(a);
	a = "Hello World!";
	qwrite(a);//prints "Hello World!" on terminal

___
## Data types
In QScript, there are 2 basic data types, string and double. We don't count 
arrays in this. QScript lets you convert between data types using these functions:  

	string(125);//it'll return 125 in string
	double("125");//it'll return "125" as a double

___
## Arrays  
In QScript, arrays are dynamic, meaning their size can be changed while the script is being executed. 
Arrays work like variables, you have to initialize them using `new`, and then make them an array using `array()`:  

	new(a);
	a = array();//makes a an array
	a = setLength(a,2);//Makes space for 2 elements
	a[0] = "Hello";
	a[1] = " World!"
	qwrite(a[0],a[1]);
  
You can also read the length of an array using `getLength`:  
`qwrite(string(getLength(a)));`   