### Terminology
`A` refers to the item on top of the stack, `B` to the next one, etc. Every command has a fixed arity but might accept different combinations of types.
### Types
IPOS knows the following types:
* `<str>  -> ` String
* `<int>  -> ` Integer
* `<cmd>  -> ` Commands
* `<item> -> ` Either string, integer or commands

### Stack manipulation

Command | Arguments | Description | Example
:-----: | :-------- | :---------- | :---
`_` | `A<item>` | Duplicates the top item | `["abc", 23] -> ["abc", 23, 23]`
`;` | `A<item>` | Discards the top item | `["abc", 23] -> ["abc"]`
`@` | `C<item> B<item> A<item>` | Pushes the 3rd item to the top and shifts the other two down | `["abc", 23, "def", "ghi"] -> ["abc", "def", "ghi", 23]`
`/` | `B<item> A<item>` | Swaps the top two items. | `["abc", 23, "def"] -> ["abc", "def", 23]`
`$` | `A<int>` | Copies the item with the index A to the top of the stack. The item on the bottom has the index 0. | `1$ ["abc", 23] -> ["abc", 23, "abc"]`
`#` |  | Clears the stack | `["abc", 23] -> []`
`:` |  | Reverses the stack | `["abc", 1, 3] -> [3, 1, "abc"]`

###String processing

Command | Arguments | Result | Description | Implemented
:-----: | --------- | ------ | ----------- | :---:
`r` | `A<str>` | `<str>` | Reverses the string | :white_check_mark: 
`s` | `B<str> A<str>` | `<str>` | Strips leading and trailing `B`s from `A`| :white_check_mark: 
    | `B<str> A<int>` | `<str>` | Strips `A` leading and trailing characters from `B` | :white_check_mark: 
`p` | `A<int>` | `<str>` | Convert Integer to String | :x:
    | `A<str>` | `<int>` | Convert String to Integer, removes every non-digit character in A first. | :x:
`b` | `B<int> A<int>` | `<str>` | Convert `A` to base `B`. | :x:
    | `B<str> A<int>` | `<int>` | Convert `B` to decimal from base `A` | :x:
    | `B<str> A<str>` | `<int>` | Convert `B` to decimal from base `A` while `A` gets parsed to an Integer, using the same process as in `p`. | :x:
`j` | `A<str>` | `<str>` | Joins the stack bottom to top on `A`. | :x:
`-` | `B<str> A<str>` | `<str>` | Remove all characters in `A` from `B`. | :x:
    | `B<str> A<int>` | `<str>` | Remove every `A`th character from `B`. | :x:

### Functional programming

Command | Arguments | Result | Description | Implemented
:-----: | --------- | ------ | ----------- | :---:
`=` | `B<item> A<str>` | `<item>` | Assign `B` to a variable named `A`. Leaves `A` on the stack. `A` can only be one character long. | :white_check_mark:
`{` | `A<str>` | `<cmd>` | Converts `A` to a set of commands | :white_check_mark: 
`}` | `A<cmd>` | | Executes `A` using and manipulating the current stack. | :white_check_mark: 
`~` | `B<str> A<cmd>` | `<str>` | Applies `A` to every character in `B`. | :white_check_mark: 
`%` | `C<str> B<str> A<cmd>` | `<str>` | Splits `C` on `B`, applies `A` to every part of the result and joins the result on `B`. | :white_check_mark: 
`?` | `C<str> B<str> A<cmd>` | `<str>` | Same as `%` but only applies `A` with a 50% chance. | :white_check_mark: 