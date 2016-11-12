# Syntax Analysis

## What does this phase do?
Actually, syntax analysis begins almost the same time as lexical analysis since we use *Lex* and *Yacc* to do the real work and they works simultaneously.

But suppose we have done lexical analysis, we now have many valid tokens. With these tokens, we can compose a lot of statements. However, among these statements, some are meaningful, some are not. Again, we take C language statements for an example:

	int var = 0;
	int 0 = var;

The two statements listed above are all formed with the same four valid tokens: `int`, `var`, `=`, `0`. The first one is a valid statement which declares a *int* variable *var* in C context, but the second is not.

That is what this phase do, it analyze the token sequence to see whether it forms some valid statement. For details about tiger language syntax, see **Tiger Language Reference Manual** page of this wiki.

## Tools used
Here, as described in tiger book, i used [***Yacc***][yacc-link] to do the syntax analyze work of this compiler.

## Note
While using *Yacc* to implement this phase, i found the most difficult thing is to design a grammar without ambiguity. Fortunately, this has already been done by the author.(-_- thanks to Andrew W. Appel)



[yacc-link]:	http://dinosaur.compilertools.net/yacc/