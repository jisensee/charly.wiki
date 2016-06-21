### Notes
* `A` refers to the item on top of the stack, `B` to the next one, etc. Every command has a fixed arity but might accept different combinations of types.
* With the exception of `#`, every command-object that gets applied to an item uses it's own stack which is initialized to the value of the item that it gets applied to. At the end of the execution of the command-object this stack gets joined into one string, just like the main stack of the program.
* Unless noted otherwise, all commands pop their arguments from the stack and leave the result.
* All command bindings here are not final yet. The basic commands will probably not get changed, but I will move lesser used commands to non-ASCII characters and use ASCII-characters for the most frequently used functions.

### Types
IPOS knows the following types:
* `<str>  -> ` String
* `<int>  -> ` Integer
* `<cmd>  -> ` Command
* `<arr>  -> ` Array
* `<rgx>  -> ` Regex
* `<itm>  -> ` Item, any of  the ones above

Command | Arguments | Result | Description | Implemented
:-----: | --------- | ------ | ----------- | :---:
`A` | `B<str> A<str>` | `<str>` | Splits `B` on `A`, sorts all parts in ascending order and joins the result back on `B`. | :white_check_mark: 
`a` | `C<str> B<str> A<cmd>` | `<str>` | Splits `C` on `B` and sorts the parts ascending with the key calculated by `A`. `A` maps each part into one string which gets converted into an integer, removing non-digit characters before. This mapping string is obtained by joining the stack bottom to top. If no digit is found in this string, it's length is used as key. The sorted parts get joined back on `B`. | :white_check_mark: 
`b` | `B<int> A<int>` | `<str>` | Convert `A` to base `B`. | :x:
    | `B<str> A<int>` | `<int>` | Convert `B` to decimal from base `A` | :x:
    | `B<str> A<str>` | `<int>` | Convert `B` to decimal from base `A` while `A` gets parsed to an Integer, using the same process as in `p`. | :x:
`C` | `B<str> A<rgx>` | `<arr>` | Splits `B` on the matches of `A` and pushes an array of the resulting substrings discarding empty ones. T | :white_check_mark:
    | `B<str> A<str>` | `<arr>` | Splits `B` on `A` and pushes an array of the resulting substrings discarding empty ones. T | :white_check_mark:
    | `B<str> A<int>` | `<arr>` | Split `B` into pieces of length `A`. Last elemelent is shorter if necessary | :white_check_mark:
    | `B<int> A<str>` | `<arr>` | Split `A` into `B` pieces of equal length. First elements one longer if necessary | :white_check_mark:
    | `B<str> A<cmd>` | `<arr>` | Split `B` on newlines and apply `A` to every element. | :white_check_mark:
`c` | `B<str> A<str>` | `<int>` | Count number non-overlapping of matches of the regex `A` in `B`. | :white_check_mark:
`D` | `B<str> A<str>` | `<str>` | Same as `A` but sorts descending | :white_check_mark:
`d` | `C<str> B<str> A<cmd>` | `<str>` | Same as `a` but sorts descending | :white_check_mark:
`e` | `A<str>` | `<int>` | Executes the numeric calculations in `A` using Python syntax. Characters that are not in `1234567890+-/*()` get removed before. | :white_check_mark:
`F` | `B<str> A<cmd>` | `<str>` | Applies `A` to every character of `B` and removes characters that get mapped to an empty string. | :x:
    | `B<arr> A<cmd>` | `<arr>` | Applies `A` to every element of `B` and remomes elements that get mapped to an empty string. | :x:
`f` | `C<str> B<str> A<cmd>` | `<str>` | Splits `C` on `B`, applies `A` to every substring, removes substrings which get mapped to an empty string and joins the remaining substring back on `B`. | :x:
`h` | `A<str>` | `<str>` | Takes the first character of `A`. Pushes nothing if `A` is empty. | :white_check_mark: 
    | `A<int>` | `<int>` | Increments `A`. | :white_check_mark: 
`i` | `C<str> B<str> A<int>` | `<str>` | Insert `B` into `C` at index `A`. | :white_check_mark: 
    | `C<str> B<int> A<str>` | `<str>` | Insert `A` after every `B`th character in `C` | :white_check_mark: 
`j` | `A<str>` | `<str>` | Joins the stack bottom to top on `A`. | :white_check_mark: 
    | `A<int>` | `<str>` | Joins the top `A` stack items bottom to top into one string. | :white_check_mark: 
    | `A<arr>` | `<str>` | Converts every element in `A` to a string and joins them into one string. | :white_check_mark: 
`k` | `A<str>` | `<str>` | Swaps the case of every character in `A`. | :white_check_mark: 
`l` | `A<str>` | `<str>` | Convert `A` to lowercase. | :white_check_mark: 
`m` | `C<str> B<str> A<str>` | `<str>` | Joins all matches of the regex `B` in `C` on `A`. Overlapping matches are handled as one match. | :x:
`o` | `A<str>` | `<str>` | Sorts `A` ascending | :white_check_mark: 
    | `A<arr>` | `<arr>` | Sorts `A` ascending by using the string representation of each element as key. | :white_check_mark:
`p` | `A<int>` | `<str>` | Converts an Integer to a String. | :x:
    | `A<str>` | `<int>` | Converts a String to an Integer, removes every non-digit character in A first. | :x:
`R` | `C<str> B<str> A<str>` | `<str>` | Replaces all non-overlapping occurences of `B` in `C` with `A`. | :white_check_mark:
    | `C<str> B<rgx> A<rgx>` | `<str>` | Same as with `<str>` as `A` and `B` but uses regex matching | :x:
`r` | `A<str>` | `<str>` | Reverses `A`. | :white_check_mark: 
`s` | `B<str> A<str>` | `<str>` | Strips leading and trailing `A`s from `B`| :white_check_mark: 
    | `B<str> A<int>` | `<str>` | Strips `A` leading and trailing characters from `B` | :white_check_mark: 
`t` | `A<str>` | `<int>` | Length of `A`. | :white_check_mark:
`u` | `A<str>` | `<str>` | Convert `A` to uppercase. | :white_check_mark:
`v` | `A<str>` | `<str>` | Takes the last character of `A`. Pushes nothing if `A` is empty. | :white_check_mark:
    | `A<int>` | `<int>` | Decrements `B`. | :white_check_mark:
`w` | `A<str>` | `<str>` | Removes all newlines from `A` | :white_check_mark: 
`x` | `B<str> A<str>` | `<str>` | Removes all non-overlapping matches of the regex `A` in `B` from `B` | :white_check_mark:
`y` | `A<str>` | `<str>` | Takes all but the first character of `A`. Pushes nothing if `A` has only one character. | :white_check_mark:
`z` | `A<str>` | `<str>` | Takes all but the last character of `A`. Pushes nothing if `A` has only one character. | :white_check_mark:
`ß` | `A<arr>` | `<itm>...` | Pushed every element of the array to the stack. The first element of the array will be on the bottom. | :white_check_mark: 
`§` | `A<itm>...` | `<arr>` | Wraps the entire stack into an array | :white_check_mark: 
`+` | `B<str> A<str>` | `<str>` | Concatenates `B` and `A`. | :white_check_mark: 
    | `B<int> A<int>` | `<str`  | Converts `B` and `A` to strings and concatenates them. | :white_check_mark: 
`-` | `B<str> A<str>` | `<str>` | Removes all characters in `A` from `B`. | :white_check_mark: 
    | `B<str> A<int>` | `<str>` | Removes every `A`th character from `B`. | :white_check_mark:
`*` | `B<str> A<int>` | `<str>` | Repeats `B` `A` times. | :white_check_mark: 
    | `B<int> A<str>` | `<str`> | Repeats every character in `A` `B` times. | :white_check_mark: 
`:` | `C<str> B<int> A<int>` | `<str>` | Slice, C[B : A] in Python. Uses modular indexing. | :white_check_mark: 
`<` | `B<str> A<int>` | `<str>` | Takes the first `A mod len(B)` charcters from `B`. Pushes nothing if `B` is empty. | :white_check_mark:
`>` | `B<str> A<int>` | `<str>` | Takes the last `A mod len(B)` charcters from `B`. Pushes nothing if `B` is empty. | :white_check_mark:
`=` | `B<itm> A<str>` | `<itm>` | Assigns `B` to a variable named `A`. Leaves `A` on the stack. `A` can only be one character long. | :white_check_mark:
`#` | `A<cmd>` | | Executes `A` using and manipulating the current stack. | :white_check_mark: 
`~` | `B<str> A<cmd>` | `<str>` | Applies `A` to every character in `B`. | :white_check_mark: 
`%` | `C<str> B<str> A<cmd>` | `<str>` | Splits `C` on `B`, applies `A` to every part of the result and joins the result back on `B`. | :white_check_mark: 
`?` | `C<str> B<str> A<cmd>` | `<str>` | Same as `%` but only applies `A` with a 50% chance. | :white_check_mark: 
`_` | `A<itm>` | | Duplicates the top item | :white_check_mark: 
`;` | `A<itm>` | | Discards the top item | :white_check_mark: 
`@` | `C<itm> B<itm> A<itm>` | | Pushes the 3rd item to the top and shifts the other two down | :white_check_mark: 
`/` | `B<itm> A<itm>` | | Swaps the top two items. |:white_check_mark: 
`$` | `A<int>` | | Copies the item with the index A to the top of the stack. The item on the bottom has the index 0. Uses modular indexing. | :white_check_mark: 