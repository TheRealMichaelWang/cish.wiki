These four primitive types, [described in more detail here](https://github.com/TheRealMichaelWang/superforth/wiki/Type-Declarations#primitive-types), form the foundation of SuperForth. 

# Integers and Floats
Integer declarations are composed of alphanumeric strings with no decimal dots, such as:
* ```69```
* ```7734206```
* ```8008```
If you'd like to declare a hex value, use the following syntax:
* ```16h```
* ```27h```
Floats are declared with alphanumeric strings *with* a decimal dot:
* ```69.69```
Moreover, in order to force a whole number to be parsed as an float instead of an integer, simply append an f flag:
* ```69f```
* ```8008132f```
# Characters
Superforth only supports byte sized characters, so wide encodings like UTF-16 wouldn't work. ASCII or UTF-8 ought to work though.
* ```'a'```
* ```'b'```
* ```'c'```
# Booleans
Always two there are: ```true``` or ```false. No more, no less.
