Welcome to the fantomEngine wiki!

> Cerberus X language reference

This manual describes the syntax and general concepts behind the core Cerberus X language.

>> Contents

[About this reference](#about)~n
[Programs and declarations](#programs)~n
[Strict mode](#strict)~n
[Comments](#comments)~n
[Identifiers](#identifiers)~n
[Types](#types)~n
[Variables](#variables)~n
[Constants](#constants)~n
[Expressions](#expressions)~n
[Statements](#statements)~n
[Functions](#functions)~n
[Methods](#methods)~n
[Classes](#classes)~n
[Generics](#generics)~n
[Interfaces](#interfaces)~n
[Exceptions](#exceptions)~n
[Modules](#modules)~n
[Public and private](#visibility)~n
[External declarations](#extern)~n
[Memory management](#memory)~n
[Preprocessor](#preprocessor)

<a name="about">
>> About this reference
</a>

A monospaced font is used for program code examples, for example:
<pre>
Function Main()
    Print "Hello World!"
End
</pre>

Language syntax explanations are generally formatted as follows:

* Anything that appears in *bold* indicates literal text. For example: *Function* means the actual text 'Function'.

* Anything that appears in %italics% indicates other syntax. For example: %Identifier% means any text that is a valid identifier.

* Anything that appears in square brackets [ ] is optional. For example: [ *Step* ] means the literal text *Step* is optional.

* The pipe character | is use for alternatives. For example: *To* | *Until* means you can use *To* or *Until* - but not both.

* A three dots ellipsis is used to indicate repetition.

These rules are not strictly followed. Where it makes sense to do so, syntax may be shown in a simplified form with explanatory notes.

<a name="programs">
>> Programs and declarations
</a>

A Cerberus X program consists of one or more modules, each of which is a separate file, consisting of a series of declarations. 

A declaration associates a 'meaning' with an identifier. For example, this declaration...

<pre>
Global x:Int
</pre>

...indicates that the identifier 'x' is a global variable of type 'Int' (an integer).

