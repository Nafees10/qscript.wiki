In QScript, _just like any other lang_, there are operators. There is no order of operation, QScript just executes left-to-right  
###+  
Use + for addition of 2 doubles:  
`qwrite(string(2+2));`  
___
###-  
Use - for subtraction of 2 doubles:  
`qwrite(string(4-2));`  
___
###*  
Use * for multiplication of 2 doubles:  
`qwrite(string(2*2));`  
___
###/  
Use / for division of 2 doubles:  
`qwrite(string(4/2));`  
___
###%  
Use % to get remainder for division of 2 doubles:  
`qwrite(string(5%2));//gives 1`  
___
###~  
Use ~ for concatenation of 2 strings:  
`qwrite("Hello "~"World!");`  
___
##Comparison operators:  
These operators are used to compare 2 values, and give the result in either 1(true) or anything-other-than-1(false). They are used like this: `value1 OPERATOR value2`  
##==
If both values are same, returns 1.  
##<
If value1 is smaller than value2, returns 1.  
##>
If value2 is smaller than value1, returns 1.  
##<=
If value1 is smaller than or equal to value2, returns 1.  
##>=
If value1 is greater than or equal to value2, returns 1.  