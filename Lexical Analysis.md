# Lexical Analysis

## Tools used
Here, as described in tiger book, i used [***Lex***][lex-link] to do the lexical analyze work of this compiler.

## Position tracking
Position tracking is necessary, there are two main reasons:

*	**Later phases used** : In this compiler, syntax analysis and semantic analysis are down in different time, but these two phases both need position information to some meaningful things, so, we have to keep token positions.
*	**Error reporting** : There are also many phases where position information is needed when reporting errors.

## Data keeping
Source files are actually plain strings written in certain format. Among these strings, some are important and useful, such as integer values and  strings values. So, while processing, we have to keep these data into some places. Here, i make some memory locations to hold these data (see **lexString.c**)

## Escape characters
### Why needed?
Some special characters are hard to type and see, these include non-printable characters and control characters。

### Process
Tiger language supports escape characters. To treat these "different" characters uniformly, we have to translate them into real characters.

## New lines
**CRLF**(carriage return, line feed) and **LF**(line feed) are two different representations of newline in Windows and Linux platforms. So, under Linux systems, we have to use `\n` to represent a newline; under Windows systems, we have to use `\r\n` to represent a newline.

## Error report
When analysis encountered an error, it needs to report it. Maybe printing error positions and text.







[lex-link]:	http://dinosaur.compilertools.net/lex/index.html