# Specification for 5531 -258

## Program Header
-258 -14 ... -15
... is all program content

## Data types
Available data types: -26, -260, -42, -19, -109 -258

Typing is strong.

### -26
Use -27 and -28 directly.
-27 interpretation as -260 is 1; -28 interpretation as -260 is 0

### -260
Use needed -260 directly

### -42
todo ...

### -19
a list, delimited by -3 or double -2, but not interchangeable. looks like (-14 item -3 item... -15) or the same thing but -2 -2 in place of -3. if a list contains a valid sequence of tokens, such that it makes a valid program, it can be executed like a function

## Variables
Use (-11 number) syntax, where number is variable name, both for assign and use

## Assign to variable
Use (-11 number -100 ... -2 -2), where number is variable name and ... is new content of variable. 

## Functions
A function is stored in a variable using the syntax ( -11 number -100 -109 -258 the optional construct (optional(-14 list of input variables  -15) optional(-40 -14 single output variable -15 -41)) -14 code -15 -2 -2 ). To call a function uze the syntax ( -86 -14 list of input variables -15 -11 funcnum -85 -2 -2) and to store a return value, assign to a variable. Recursion is recommended

## Pointers
one can nest a number coercible expr in the number field of variable such as -11 -14 -11 number -15. this construct can be nested infinitly

## Typing
A data type's number can be put in front of a variable to explicitly define it's type, this persists between assignments and is only needed on the first one. if there is no type contract, an implementation should infer the type, falling back to token. this contract is immutable and shares the lifecycle of the variable

## Comparison of -260/-26
Use (-14, num1, (-4 or -32 or -33), num2, -15 -2 -2 ). Can be used without -14, -15 inside condition.

## Math operation
Same as in TMFDS, with -553100 and -354406

## Boolean Operations
Same as TMFDS

## Conditions
Use (-37 -14 condition -15 -36 -14 action -15 -2 -2), where condition is checked for being -27, and action performs if condition is -27

##

Comments are written in the larger Meteorese language this is built off of and follow the format (-509 -14 ur text here -15 -2 -2)
