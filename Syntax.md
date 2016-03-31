There are 5 syntax elements in IPOS:
* String literals wrapped in double quotes `"`. A closing quote is not necessary if it would be the last character of the program.
* Integer literals using the digits `0-9`. To push multiple Integer literals in a row seperate them with whitespaces.
* Single character string literals, started with an apostrophe `'`. Only the following character gets pushed as a string literal.
* Commands literals wrapped in backticks \`. A closing backtick is not necessary if it would be the last character of the program. A Commands literal can be executed using the `#` command.
* Commands. Everything that is not a literal is a command and manipulates the stack in a certain way. A list of all commands is available [[here|Commands]]. All commands pop the needed arguments from the stack and push a result.