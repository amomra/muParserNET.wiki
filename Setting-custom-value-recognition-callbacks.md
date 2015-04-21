# Setting custom value recognition callbacks #

The parser default `muParser` implementation scans expressions only for floating point values. Custom value recognition callbacks can be used in order to implement support for binary, hexadecimal or octal numbers. These functions are called during the string parsing step and allow client code to scan portions of the original expressions for special values. Their callback functions must be compatible with the following delegate:
```C#
bool IdentFunction(string remainingExpr, ref int pos, ref double value);
```
If the parser reaches an a position during string parsing that could represent a value token it tries to interpret it as such. If that fails the parser sucessively calls each of the external value recognition callbacks in order to give them a chance to make sense out of what has been found. If all of them fail the parser continues to check if it is a variable or another kind of token.

In order to perform the task of value recognition the callback functions take a `string`, a `int` reference and a `double` reference as their arguments. The `string` contains the remaining expression starting from the current position in the expression string. The second argument is a reference to an integer value representing the index of that position relative to the start of the expression string. This value must be increased by the length of the value entry if one has been found. In that case the value must be written in the third argument which is a reference of type `double`. The return value is of type `bool` and indicates whether a value was found or not.

The following code snippet shows a sample implementation of a function that reads and interprets binary values from the expression string. For this sample to work binary numbers must be preceded with a `#` (i.e. `#1000101`).
```C#
bool IsBinVal(string remainingExpr, ref int pos, ref double val)
{
    if (remainingExpr[0] != '#')
        return false;

    uint iVal = 0, iBits = sizeof(uint) * 8;
    int i = 0;
    for (; (remainingExpr[i + 1] == '0' || remainingExpr[i + 1] == '1') && i < iBits; ++i)
    {
        iVal |= (uint)(remainingExpr[i + 1] == '1') << ((iBits - 1) - i);
    }

    if (i == 0)
        return false;

    if (i == iBits)
        throw new Exception("Binary to integer conversion error (overflow).");

    val = (double)(iVal >> (iBits - i));
    pos += (int)i + 1;

    return true;
}
```
Once you have the callback you must add it to the parser. This can be done with:
```C#
parser.AddValIdent(IsBinVal);
```