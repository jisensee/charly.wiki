## Terminology
A refers to the item on top of the stack, B to the next one, etc. Every command has always a fixed arity, but might accept different combinations of types.
## Types
IPOS know the following types:
* <str> A string
* <int> An integer
* <item> Either string or integer

## Stack manipulation

Command | Arguments | Description
--- | --- | ----
_ | A&lt;item> | Duplicates the top item
; | A&lt;item> | Discards the top item