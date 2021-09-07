Type Arguments(aka Generic Type Arguments, Generics) in Superforth involve more pattern matching than traditional Java like type arguments for classes. Because structures are currently unsupported, type arguments are only found in procedure literal definitions. In SuperForth, type arguments are declared like the following example: ```typearg elemType```. It's composed of the ```typearg``` keyword, followed by a type identifier. 

# Type Matching
Suppose you define two types: ```typearg keyType``` and ```typearg valueType```. Every value passed in via procedure call arguments will have it's type matched according to ```keyType``` and ```valueType``` respectively. Within the procedure literal declaration, type arguments typecheck against each other normally, the same way primitives do. A type of ```typearg a``` would pass in a typecheck against another ```typearg a```, however it wouldn't against ```typearg b```. The following example demonstrates the above supposition:
```
proc (typearg keyType key, typearg valueType valueType) returns typearg valueType{
   //some random code here.
}
```
In the above example, the procedure returns a ```typearg valueType```, which is the type of the argument ```key```. The type checking rules and semantics remain relatively similar.

# Pattern Matching
Notice the way type arguments are inputted: ultimately it comes down to matching the types of the arguments, to the type arguments. Pattern matching comes into play when the type arguments for super types are, quite literally, type arguments for generics. For example if we try to match:
```
auto hello = proc (array<typearg elemType> a, typearg elemType key) return bool {
  //finds if key exists in a.
}
array<int> a = [1,2,3,4,5,6,7,2]
bool find = hello(a, 2);
```
The same would work, however the element type of array ```a``` would have to be the same type as ```key```.

# More Examples
Here are a few more examples to familiarize yourself with SuperForth's type arguments.
## For All
Here's a classic cliche implementation of forall. Commonplace in functional programming, forall utilizes higher-order functions to iterate through an array.
```
global auto forall = proc (array<typearg elemType> a, proc<nothing, typearg elemType> func) return nothing {
	int i = 0;
	while(i < #a) {
		func(a[i]);
		i = i + 1;
	}
	return;
};
```
## Map
Map, in essence, applies a transformation function to each of an arrays elements.
```
global auto map = proc (array<typearg elemType> a, proc<typearg elemType, typearg elemType> func) return array<typearg elemType> {
	array<typearg elemType> output = new typearg elemType[#a];
	int i = 0;
	while(i < #a) {
		output[i] = func(a[i]);
		i = i + 1;
	}
	return output;
};
```