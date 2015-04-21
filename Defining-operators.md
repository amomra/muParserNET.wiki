# Defining parser operators #

The parser is extensible with different kinds of operators: prefix operators, infix operators and binary operators. Operators can be applied to numerical values only (not to string constants).

- Postfix operators are operators that succeed values. For instance the factorial operator (`a! = a*(a-1)...*2*1`). Another application for postfix operators is their use as multipliers that can be used for implementing units.
- Infix operators are operators like the unary minus which serves as a sign or the logical not `"!(a<9)"`.
- Binary operators can be defined in order to supplement or replace the built in binary operators they require an additional parameter, the operator priority.

## Unary operators ##

Both postfix and infix operators take callback functions of type `FunType1` like the following:
```C#
double MyCallback(double val) 
{
    return val / 1000.0;
}
```
For defining postfix operators and infix operators you need a valid parser instance, an identifier string, and a third parameter marking the operator as volatile (non optimizable). The last parameter is merely a hint for the parser. It is not guaranteed that optimization will take place. If a function is marked as being optimizable function calls may be replaced with a precomputed result if the parser detects that the argument is a constant. This is safe for functions as long as they always return the same result when fed with the same input parameter. (An example where optimization is not desired is a function returning random numbers.)

As for `muParser` 2.2.3, `DefineInfixOprt` function have a different signature than the `DefinePostfixOprt` function. It contains an extra parameter between the second and third parameters that indicates the precedence order of the operator.
```C#
void DefineInfixOprt(string identifier, FunType1 func, uint precedence, bool allowOpt);
void DefinePostfixOprt(string identifier, FunType1 func, bool allowOpt);
```
To define the operators:
```C#
// Define an infix operator
parser.DefineInfixOprt("!", MyCallback, 6, false); // 6 is the default precedence value

// Define a postfix operators
parser.DefinePostfixOprt("m", MyCallback, false);
```

## Binary operators ##

muParser has 15 Built in binary operators but sometimes it might be necessary to add additional custom binary operators. Examples are `shl` or `shr`, the "shift left" and "shift right" operators for integer numbers. You can bind any callback of type `FunType2` as a binary operator to `muParserNET`. The operator can then be defined by using the functions `DefineOprt`:
```C#
ParserBase::DefineOprt(string ident,
                       FunType2 function,              
                       uint precedence,
                       OprtAssociativity associativity,
                       bool optimizeable);
```