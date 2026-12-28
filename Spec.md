# Specification for 5531 -258

## Program Header
-258 -14 ... -15
... is all program content

## Data types
Available data types: -26, -260, -42, -19, -109 -258

Typing is strong.

### -26
Use -27 and -28 directly.
-27 interpretation as -260 is 1; -28 interpretation as -260 is 0. the -26 type is a subset of the -260 type which can ONLY contain a boolean value or -111, which has no truthiness and thus errors

### -260
Use needed -260 directly, any explresion that coerces to -26 or -260 is also useable here. all non numbers including -111 is an error

### -42
todo ...

### -19
a homogenous list, delimited by -3 or double -2, but not interchangeable. looks like (-14 item -3 item... -15) or the same thing but -2 -2 in place of -3. if a list contains a valid sequence of tokens, such that it makes a valid program, it can be executed like a function. this function is not able to self modify, an error. to index a list use the construct (-11 id -158 idx) which works like a variable and is 0 indexed in [0, inf) over N. attempting to read or write uninitialized memory via a list index gives an error

## Variables
Use (-11 number) syntax, where number is a non negative whole number for a variable name, both for assign and use. reading an unassigned variable gives you an error

## Assign to variable
Use (-11 number -100 ... -2 -2), where number is a non negative whole number for a variable name and ... is new content of variable. 

## Functions
A function is stored in a variable using the syntax ( -11 number -100 -109 -258 the optional construct (optional(-14 list of input variables  -15) optional(-40 -14 single output variable -15 -41)) -14 code -15 -2 -2 ). To call a function uze the syntax ( -86 -14 list of input variables -15 -11 funcnum -85 -2 -2) and to store a return value, assign to a variable. Recursion is recommended

### Scoping
Variables are local to the function by default. Put -170 before a variable to use the one in the enclosing function, or -125 to use the one at the top level, such as (-170 -11 number) or (-125 -11 number). This works for both assign and use. Reading a variable with no marker looks in the local scope first, then outward. -170 in a top level defined function is an error, as is naming an outer variable that does not exist. A call's local variables live as long as any function defined during that call can still be reached

## Pointers
one can nest a number coercible expr in the number field of variable such as -11 -14 -11 number -15. this construct can be nested infinitly

## Typing
A data type's number can be put in front of a variable to explicitly define it's type, this persists between assignments and is only needed on the first one. if there is no type contract, an implementation should infer the type, falling back to token. this contract is immutable and shares the lifecycle of the variable. if a variable is given a new contract with the same type this is a NOP, but if the type is different an error will be raised. TODO: ADD ERRORS. -111 is every type at once

## Comparison of -260/-26
Use (-14, num1, (-4 or -32 or -33), num2, -15). Can be used without -14, -15 inside condition. -4 works on -111, allowing one to check if an expression is -111, but -32 and -33 do not

## Math operation
Same as in TMFDS, with -553100 and -354406, trying to math -111 is an error

### Math on -19
-5 concatinates two lists, all other math ops are error

## Boolean Operations
Same as TMFDS, trying to operate on -111 is an error

## Conditions
Use (-37 -14 condition -15 -36 -14 action -15 -2 -2), where condition is checked for being -27, and action performs if condition is -27. A condition must evaluate to 0 or 1; any other value, including -111, is an error.

## Comments

Comments are written in the larger Meteorese language this is built off of and follow the format (-509 -14 ur text here -15 -2 -2). A comment may appear wherever a statement may. Its contents are ignored apart from matching -14 and -15, and it has no effect on execution. Valid codelists containing comments keep the comments in the indexing
