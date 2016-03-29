### Terminology
`A` refers to the item on top of the stack, `B` to the next one, etc. Every command has a fixed arity but might accept different combinations of types.
### Types
IPOS knows the following types:
* `<str> -> ` String
* `<int> -> ` Integer
* `<item> -> ` Either string or integer

### Stack commands

Command | Arguments | Description | Example
--- | --- | --- | ---
_ | A&lt;item> | Duplicates the top item | `["abc", 23] -> ["abc", 23, 23]`
; | A&lt;item> |Discards the top item | `["abc", 23] -> ["abc"]`
@ | A&lt;item> B&lt;item> C&lt;item>| Push the 3rd item to the top and shift the other two down | `["abc", 23, "def", "ghi"] -> ["abc", "def", "ghi", 23]`
~ | A&lt;item> B&lt;item> | Swaps the top two items. | `["abc", 23, "def"] -> ["abc", "def", 23]`
$ | A&lt;int> | Copies the item with the index A to the top of the stack. The item on the bottom has the index 0. | `1$ ["abc", 23] -> ["abc", 23, "abc"]`
# |  | Clears the stack | `["abc", 23] -> []`

###All other commands

Command | Arguments | Description | Implemented
--- | --- | --- | ---
r | A&lt;str> | Reverses the string | Yes