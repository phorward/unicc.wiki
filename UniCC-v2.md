This page serves as an drafting scrabble for an upcoming version 2 of the UniCC parser generator.

- Influences by [liphorward](https://github.com/phorward/phorward) and [pynetree](https://github.com/phorward/pynetree)
- Allow for semantic actions as well as directed AST nodes, which can later evolve to functions.
- Whitespace sensitivity shall be supported.
- Re-using the C and Python templates from UniCC v1 with only a few modifications.
- Parser interpreter for grammar prototyping, testing and research.

This is what's planned to become UniCC v2:
![UniCCv2 components figure](http://phorward.info/unicc2/photo_2017-12-07_20-54-35.jpg)

Notable changes to the grammar definitions are:

- No more semicolons
- Colons (:) instead of arrows (->)
- Hashes as comments (#)
- Terminal symbols are always defined by an upper-case starting letter
- Nonterminals are always defined by an lower-case starting letter
- := and = define AST construction operators
- The target language for grammars only using AST constructs may be defined at the command-line, but MUST be defined in the input file if the file contains semantic code blocks

Scribble for a language-independent AST-based definition:

```
%ignore         ' \t'+
Integer         := [0-9]+

%left           '+' '-'
%left           '*' '/'

//Defining the grammar
calculator$     := expression
expression      : expression '+' expression  = add
                | expression '-' expression  = sub
                | expression '*' expression  = mul
                | expression '/' expression  = div
                | '(' expression ')'
                | Integer
```
Example draft for a classic, semantic-based actions grammar.
```
%target         python
%ignore         ' \t'+
Integer         : [0-9]+                         {{- @@ = int(@1) -}}

%left           '+' '-'
%left           '*' '/'

//Defining the grammar
calculator$     : expression                     {{- print(@1) -}}
expression      : expression:l '+' expression:r  {{- @@ = @l + @r -}}
                | expression:l '-' expression:r  {{- @@ = @l - @r -}}
                | expression:l '*' expression:r  {{- @@ = @l * @r -}}
                | expression:l '/' expression:r  {{- @@ = @l / @r -}}
                | '(' expression ')'
                | Integer
```