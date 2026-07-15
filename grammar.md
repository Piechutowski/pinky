# Pinky — Grammar

**a toy scripting language to teach about compilers**

### Reference

- [Syntax](syntax.md)
- [Grammar](grammar.md)

---

## Grammar

Pinky's grammar is designed to be simple and sane to reduce implementation friction and help you get your feet wet when writing your first interpreter or compiler.

Below you'll find the grammar in EBNF form for each symbol.

### Notation

The grammar is written in **EBNF** (Extended Backus–Naur Form, ISO/IEC 14977). The operators used are:

| Notation | Meaning |
|----------|---------|
| `=` | defines a rule |
| `;` | terminates a rule |
| `,` | concatenation (this is followed by that) |
| `\|` | alternation (this or that) |
| `[ ... ]` | optional — zero or one occurrence |
| `{ ... }` | repetition — zero or more occurrences |
| `( ... )` | grouping |
| `'...'` | a terminal (literal text) |
| `...` | informal shorthand for a range of terminals |

## EBNF

### Lexical elements

For the grammar, an *integer* is simply a sequence of one or more `digit`s. Negative numbers are implemented using the [unary minus](#ebnf) operator.

```ebnf
digit      = '0' | '1' | ... | '9' ;
upper      = 'A' | 'B' | ... | 'Z' ;
lower      = 'a' | 'b' | ... | 'z' ;
alpha      = upper | lower | '_' ;
alnum      = alpha | digit ;
bool       = 'true' | 'false' ;
integer    = digit , { digit } ;
float      = [ integer ] , '.' , integer ;
identifier = alpha , { alnum } ;
```

### Expressions

```ebnf
expr           = or_logical ;
or_logical     = and_logical , { 'or' , and_logical } ;
and_logical    = equality , { 'and' , equality } ;
equality       = comparison , { ( '~=' | '==' ) , comparison } ;
comparison     = addition , { ( '>' | '>=' | '<' | '<=' ) , addition } ;
addition       = multiplication , { ( '+' | '-' ) , multiplication } ;
multiplication = modulo , { ( '*' | '/' ) , modulo } ;
modulo         = unary , { '%' , unary } ;
unary          = { '~' | '-' | '+' } , exponent ;
exponent       = primary , { '^' , exponent } ;
primary        = literal | grouping | funccall | identifier ;
literal        = bool | integer | float | string ;
grouping       = '(' , expr , ')' ;
```

### Statements

```ebnf
program        = stmts ;
stmts          = stmt , { stmt } ;
stmt           = expr_stmt
               | print_stmt
               | assign
               | local_assign
               | println_stmt
               | if_stmt
               | while_stmt
               | for_stmt
               | func_decl
               | func_call
               | ret_stmt ;
expr_stmt      = expr ;
print_stmt     = 'print' , expr ;
println_stmt   = 'println' , expr ;
if_stmt        = 'if' , expr , 'then' , stmts ,
                 { 'elif' , expr , 'then' , stmts } ,
                 [ 'else' , stmts ] , 'end' ;
while_stmt     = 'while' , expr , 'do' , stmts , 'end' ;
for_stmt       = 'for' , assign , ',' , expr , [ ',' , expr ] , 'do' , stmts , 'end' ;
assign         = identifier , ':=' , expr ;
local_assign   = 'local' , assign ;
func_call      = identifier , '(' , { args } , ')' ;
args           = expr , { ',' , expr } ;
func_decl      = 'func' , func_name , '(' , { params } , ')' , stmts , 'end' ;
func_name      = identifier ;
params         = identifier , { ',' , identifier } ;
ret_stmt       = 'ret' , expr ;
```

### Notes

- `string` is used by the `literal` rule but is not given its own production in the source grammar. It is a lexical token: a sequence of characters enclosed in either single (`'`) or double (`"`) quotes, as described on the [Syntax](syntax.md#strings) page.
- The `primary` rule references `funccall`, which corresponds to the `func_call` production defined under *Statements* (the source grammar spells it without the underscore in `primary`). Both names refer to the same construct.

---

[← Syntax](syntax.md)
