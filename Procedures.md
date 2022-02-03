SuperForth procedures are more akin to closures than lambadas, however they can be used as both interchangeably. They can be passed as values, arguments, return types, etc... because SuperForth embraces first class and higher order functions. A procedure literal declarations is composed of the ```proc``` keyword, followed by arguments encapsulated in parenthesis, followed by the ```return``` keyword, and finally followed by a type specifying the return type of the procedure. The example below best demonstrates the previous statement:
```
proc (int a, int b) return int {
  return a + b;
}
```
Read more about variable scoping, and how it applies to procedures [here](https://github.com/TheRealMichaelWang/superforth/wiki/Variable-Scoping).

Read more about type arguments, and how they apply to procedures [here](https://github.com/TheRealMichaelWang/superforth/wiki/Type-Arguments#in-procedures).