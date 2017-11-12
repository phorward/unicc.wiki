General collection of ideas, scribbles and snippets.

## UniCC v2

- Influences by [liphorward](https://github.com/phorward/phorward)/[pynetree](https://github.com/phorward/pynetree)
- Still hold semantic actions as well as directed AST nodes, which can later evolve to functions.
- Whitespace sensitivity shall be supported

Scribble for a language-independent AST-based definition:

```
%ignore         ' \t'+
integer         [0-9]+                       = int

%left           '+' '-'
%left           '*' '/'

//Defining the grammar
calculator$     : expression                 = expr
expression      : expression '+' expression  = add
                | expression '-' expression  = sub
                | expression '*' expression  = mul
                | expression '/' expression  = div
                | '(' expression ')'
                | integer
```
Classic, semantic-based actions
```
%target         python
%ignore         ' \t'+
integer         [0-9]+                           {{- @@ = int(@1) -}}

%left           '+' '-'
%left           '*' '/'

//Defining the grammar
calculator$     : expression                     {{- print(@1) -}}
expression      : expression:l '+' expression:r  {{- @@ = @l + @r -}}
                | expression:l '-' expression:r  {{- @@ = @l - @r -}}
                | expression:l '*' expression:r  {{- @@ = @l * @r -}}
                | expression:l '/' expression:r  {{- @@ = @l / @r -}}
                | '(' expression ')'
                | integer
```