In superforth, calling procedures is quite akin to function calls in many other programming languages. You simply place the arguments after any procedure value (from a variable, another function, array, etc...) to call.
# Examples
Here's a simple procedure call example:
```
myfunc();
```
For example, in this situation an array of procedures ```handles``` has already been declared, and an integer ```i``` has already been declared.
```
handles[i]();
```
or with arguments
```
handles[i](i);
```
# Recursion
Because of SuperForth's functional nature, it is impossible to access a variable *while* it's being declared. Ultimately, this may present itself as an issue when performing recursion. Use the ```thisproc``` keyword, to refer to the *current* procedure literal that's being declared. Here are a couple of examples:
### Fibonacci
```
auto fib = proc (int n) return int {
	if(n <= 1) {
		return n;
	}
	return thisproc(n - 1) + thisproc(n - 2);
};
global auto res = fib(35);
```
### Factorial 
```
auto fact = proc (int n) return int {
	if(n <= 1) {
		return 1;
	}
	return n * thisproc(n - 1);
};

global int res = fact(50);
```