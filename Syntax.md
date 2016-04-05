IPOS has the following syntax elements
* Integer literals using the digits `0-9`. To push multiple Integer literals in a row seperate them with whitespaces.
* String literals wrapped in double quotes `"`. A closing quote is not necessary if it would be the last character of the program.
* Single character string literals, started with an apostrophe `'`. Only the following character gets pushed as a string literal.
* Doublestring literals, wrapped in 3 forwardticks `´`. If the last quote is not given, the rest of the code is pushed as the 2nd string. This is a shortcut to push 2 strings to the stack which can happen quite frequently.
* Command literals wrapped in backticks \`. A closing backtick is not necessary if it would be the last character of the program. A Command literal can be executed using the `#` command.
* Single character command literals, started with an exclamation mark `!`. Only the following character gets pushed as a command literal.
* Variables. IPOS has a set of predefined variables which can pushed to the stack by just writing them. A list of all variables is available [[here|Variables]].
* Commands. Everything that is not a literal or a variable is a command and manipulates the stack in a certain way. A list of all commands is available [[here|Commands]]. All commands pop the needed arguments from the stack and push a result.