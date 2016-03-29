IPOS (short for _I process only strings_) is a stack-based code-golfing language heavyly optimized towards string processing.
A IPOS program can recieve an optional input string which is placed on the stack at the start. If no input is specified, the stack is empty. At the end of the program, all stack items get converted to string and get concatenated from bottom to top. Those are the only forms of in- and output.

###Syntax
An IPOS program can consist of several commands. A command can be
* an integer literal which gets immediately pushed to the top of the stack.
* a string literal which also get immediately pushed to the top of the stack. There are two types of string literals:
  * Enclosed in double quotes `"`. If a double quote does not get closed, the string literal consists of the rest of the characters in the program.
  * 