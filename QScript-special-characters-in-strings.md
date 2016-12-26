Lets say you want a new-line character in your string, how will you write it? Like this:  
`"Line1`  
`Line2"`  
No, that'll cause a syntax error. For this, we have the this slash `\`. It's not just a slash, it is used to insert special characters, like new-lines into strings. Below is a list of what combination of `\` makes what character:
- `\\` - will make a `\`, just writing `\` is not allowed!  
- `\"` - will make a `"` (quotation mark). Just writing a `"` will terminate the string there.  
- `\n` - makes a newline character.  
  
For example, if you want to write `Hello "World"!`, you will use:  
`main{`  
`qwrite("Hello \"World\"!");`  
`}`  
___
That's it.