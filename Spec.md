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
todo ...

## Variables
Use (-11 number) syntax, where number is variable name, both for assign and use

## Assign to variable
Use (-11 number -100 ... -2 -2), where number is variable name and ... is new content of variable. 

## Functions
A function is stored in a variable using the syntax ( -11 number -100 -109 -258 the optional construct (-14 list of input variables -15 -40 -14 list of output variables -15 -41) -14 code -15 -2 -2 ). To call a function uze the syntax ( -86 -14 list of input variables -15 -11 funcnum -85 -2 -2). Recursion is recommended

## Pointers
one can nest a number coercible expr in the number field of variable such as -11 -14 -11 number -15. this construct can be nested infinitly

## Typing
A data type's number can be put in front of a variable to explicitly define it's type, this persists between assignments and is only needed on the first one. if there is no type contract, an implementation should infer the type, falling back to token

## Comparison of -260/-26
Use (-14, num1, (-4 or -32 or -33), num2, -15). Can be used without -14, -15 inside condition.

## Math operation
Same as in TMFDS, with -553100 and -354406

## Boolean Operations
Same as TMFDS

## Conditions
Use (-37 -14 condition -15 -36 -14 action -15 -2 -2), where condition is checked for being -27, and action performs if condition is -27
