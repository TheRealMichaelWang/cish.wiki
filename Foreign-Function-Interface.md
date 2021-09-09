SuperForth's foreign function interface is more akin to a strange concoction of high-level opcode assembly. Generally speaking, there will be wrapper functions implemented via SuperForth's standard library. This documentation only applies to those who are developing foreign functions, those looking to modify SuperForth, and most likely not you.

# The Syntax
SuperForth Foreign functions are composed of the ```foreign``` keyword, followed by a value representing the foreign funcion's opcode, followed by a operand value, and finally by a variable that will contain the output. No typechecking occurs duirng this phase, except for the foreign function opcode expression and ensuring the third is a variable. For example:
```
foreign 123 "michael" output_var
```
would find function number 123, which may have a different functionality depending on how you modify SuperForth, send in the operand value ```"michael"```, and write the output into ```output_var```. Errors may occur because, as mentioned before foreign functions don't perform any meaningful type checking. The function will carry out its purpose regardless of whether the input values are correct.

However, if an foreign call has no input, it must have no output. Foreign call may always have inputs regardless of whether it has an output. 

# Standard Library Foreign OpCode Table
This table details the opcodes on a *standard*, unmodified SuperForth implementation. If you're using a modified version of SuperForth, consult it's developers before directly accessing foreign functions. Otherwise, it's best to use the wrapper functions they provide. 
| OpCode | Expected Operand Value | Expected Output Value | Functionality | Support/Suggested Support |
| --- | --- | --- | --- | --- |
| 0 | None | None | Aborts the Program | Guaranteed | 
| 1 | ```int``` | ```float``` | Converts a float to int | Guaranteed Support |
| 2 | ```float``` | ```int``` | Gets the floor of a float. | Guaranteed Support |
| 3 | ```float``` | ```int``` | Gets the ciel of a float. | Guaranteed Support |
| 4 | ```float``` | ```int``` | Rounds a float. | Guaranteed Support |
| 5 | ```float``` | ```array<char>``` | Converts a float to a string. | Mostly Supported |
| 6 | ```array<char>``` | ```float``` | Converts a string to a float. | Mostly Supported |
| 7 | ```int``` | ```array<char>``` | Converts an int to a string. | Mostly Supported |
| 8 | ```array<char>``` | ```int``` | Converts a string to an int. | Mostly Supported |
| 9 | ```char``` | None | Prints a character. | Mostly Supported |
| 10 | None | ```char``` | Reads a character, returns ```'\0'``` if waiting for more input. | Mostly Supported |