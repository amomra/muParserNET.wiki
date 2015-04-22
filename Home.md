# muParserNET #

This library implements a .NET wrapper for the `muParser` math parser library. It is an extensible high performance math expression parser library written in C++. It works by transforming a mathematical expression into bytecode and precalculating constant parts of the expression.

Most of the documentation on this Wiki was copied and modifed from [the `muParser` official website](http://muparser.beltoforion.de/) to describe the example codes in .NET supported languages (mostly C#).

## User guide ##

- [Getting started](https://github.com/amomra/muParserNET/wiki/Getting-started)
- [Setting and evaluating an expression](https://github.com/amomra/muParserNET/wiki/Evaluating-an-expression)
  - [Setting the expression](https://github.com/amomra/muParserNET/wiki/Evaluating-an-expression#setting-the-expression)
  - [Single return expression evaluation](https://github.com/amomra/muParserNET/wiki/Evaluating-an-expression#single-return-expression-evaluation)
  - [Multiple return expression evaluation](https://github.com/amomra/muParserNET/wiki/Evaluating-an-expression#multiple-return-expression-evaluation)
  - [Bulk mode evaluations](https://github.com/amomra/muParserNET/wiki/Evaluating-an-expression#bulk-mode-evaluations)
- [Error handling](https://github.com/amomra/muParserNET/wiki/Error-handling)
- [Defining identifier charsets](https://github.com/amomra/muParserNET/wiki/Defining-identifier-charsets)
- [Defining parser variables](https://github.com/amomra/muParserNET/wiki/Defining-parser-variables)
  - [Explicitely defining variables](https://github.com/amomra/muParserNET/wiki/Defining-parser-variables#explicitely-defining-variables)
  - [Implicit creation of new variables](https://github.com/amomra/muParserNET/wiki/Defining-parser-variables#implicit-creation-of-new-variables)
  - [Querying parser variables](https://github.com/amomra/muParserNET/wiki/Defining-parser-variables#querying-parser-variables)
  - [Removing variables](https://github.com/amomra/muParserNET/wiki/Defining-parser-variables#removing-variables)
- [Defining constants](https://github.com/amomra/muParserNET/wiki/Defining-constants)
  - [Defining parser constants](https://github.com/amomra/muParserNET/wiki/Defining-constants#defining-parser-constants)
  - [Querying parser constants](https://github.com/amomra/muParserNET/wiki/Defining-constants#querying-parser-constants)
  - [Removing constants](https://github.com/amomra/muParserNET/wiki/Defining-constants#removing-constants)
- [Setting custom value recognition callbacks](https://github.com/amomra/muParserNET/wiki/Setting-custom-value-recognition-callbacks)
- [Defining functions](https://github.com/amomra/muParserNET/wiki/Defining-functions)
  - [Defining parser functions](https://github.com/amomra/muParserNET/wiki/Defining-functions#defining-parser-functions)
  - [Bulk mode functions](https://github.com/amomra/muParserNET/wiki/Defining-functions#bulk-mode-functions)
- [Defining parser operators](https://github.com/amomra/muParserNET/wiki/Defining-operators)
  - [Unary operators](https://github.com/amomra/muParserNET/wiki/Defining-operators#unary-operators)
  - [Binary operators](https://github.com/amomra/muParserNET/wiki/Defining-operators#binary-operators)
  - [Disable built-in operators](https://github.com/amomra/muParserNET/wiki/Defining-operators#disable-built-in-operators)
- [Localization](https://github.com/amomra/muParserNET/wiki/Localization)