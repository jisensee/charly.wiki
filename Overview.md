##Introduction
IPOS (short for _I process only strings_) is a stack-based code-golfing language heavily optimized towards string processing.
An IPOS program can recieve an optional input string which is placed on the stack at the start. If no input is specified, the stack is empty. At the end of the program all stack items are converted to strings, concatenated from bottom to top and printed. Those are the only possible forms of in- and output.

##Syntax
An IPOS program consists of several commands. A command can either be a literal which gets immidiately pushed to the top of the stack or a function which manipulates the stack in a certain way. Whitespaces between commands have no effect besides seperating integer literals.

###Literals
IPOS only knows integer and string literals. An integer literal consists of the digits `0-9` without whitespaces between them. To push multiple interger literals in a row, seperate them by whitespaces. A string literal consists of a pair of double quotes `"`. Everything between them is pushed as a string literal on top of the stack. If the closing quote is missing, then everything after the first quote goes into the string. A single quote `'` can be used to push a one-character string to the stack.

###Commands
Everything that is not a literal is a command. Each of those manipulates the stack in a certain way. Usually those pop the needed arguments from the top of the stack and push the result. A list of all commands can be found [[here|Commands]].