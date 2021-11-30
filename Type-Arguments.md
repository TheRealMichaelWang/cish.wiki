In SuperForth, type arguments can be used both for procedures, and records/structures. Keep in mind, however, that type arguments are only applicable for the scope in which they are defined - that also means that one cannot access a type argument defined in a scope other than the current one, including previous defined ones, or relevant scopes that encapsulate the current scope.

As of the latest version of SuperForth, type parameters can only be used as generics - there is no associated functionality.

# Defining Type Params
Generally speaking, generic type parameters can be defined using the following syntax:
```
<param1, another_param, something_more>
```
It doesn't necessarily have to be three - in procedures, type parameters are limited by the maximum size of a type id (max 256 type params), and in records where the type arguments are limited by the amount of maximum sub-types/type argus(max 100 type args). **Note:** Generally speaking, keep all types of arguments/parameters under 100.

## In Procedures
Type arguments are specified right before value arguments in procedures. 

