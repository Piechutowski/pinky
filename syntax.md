# Pinky — Syntax

**a toy scripting language to teach about compilers**

### Reference

- [Syntax](syntax.md)
- [Grammar](grammar.md)

---

## Syntax

Pinky is designed to be simple and avoid complexity. Its syntax is largely inspired by languages like [Lua](https://lua.org/) and [Ruby](https://www.ruby-lang.org/en/).

Syntax highlight extensions for Pinky are available for [Vim](https://pinky-lang.org/pinky.vim) and [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=kevinbatdorf.vscode-pinky).

Scripts are stored in plain text files with a `.pinky` file extension. Pinky is implementation-agnostic, which means that you can use with:

- Ahead of time compilation (AOT)
- Just in time compilation (JIT)
- VM with bytecode
- IR LLVM

Or you can simply choose to interpret/run statements directly from source, from top to bottom, like a typical scripting language.

## Comments

Line comments start with `--` and end at the end of the line:

```pinky
-- This is a comment
```

## Reserved words

A reserved word (also known as a reserved identifier) is a word that cannot be used as an identifier, such as the name of a variable, function, or label. It is "reserved from use". Here are Pinky's reserved words:

```
if
then
else
true
false
and
or
while
do
for
func
end
local
print
println
ret
```

## Identifiers

Naming rules are similar to other programming languages. Identifiers start with a letter or an underscore and may contain letters, digits, and underscores.

```
x
id
flatcase
snake_case
camelCase
PascalCase
_acc
MAX_SPEED
```

Pinky is [case-sensitive](https://en.wikipedia.org/wiki/Case_sensitivity).

## Whitespace

Whitespace characters are ignored by the language; that includes *space* and *tab*. Different from languages like Python, Pinky does *not* consider indentation as syntax.

```pinky
if x == 0 then print(x + 1) end
```

## Variables

Pinky is a dynamically typed language, which means that the type of a variable is assigned at runtime based on its value. The core language offers just three primitive types: `number`, `string`, and `bool`.

```pinky
score := 5
name := 'Pinky'
isrunning := true
```

The only exception is if your target architecture does not support *floats*. In that case, you are welcome to implement Pinky only using *integers*.

## Numbers

All numbers in Pinky are stored as 64-bit floating-point numbers, regardless if the literal read by the tokenizer was an `integer` or a `float`.

```pinky
pi := 3.141592   -- stored as a double-precision float
numlives := 0    -- also stored as double-precision float
```

The only exception is if your target architecture does not support *floats*. In that case, you are welcome to implement Pinky only using *integers*.

## Strings

Strings literals start end end with either double or single quotes.

```pinky
text := 'This is a valid string'
name := "This is also a valid string"
```

Strings can be concatenated using the `+` operator. If you are trying to concatenate a number or a boolean with a string, the result is automatically converted to a string.

```pinky
speed := 76.68
text := 'The current speed is: ' + speed
```

## Expressions

Expressions in Pinky always result in a value.

```pinky
2 + 13      -- [ans: 15] A single expression is a valid statement
2 + 4*3     -- [ans: 14] Operator precedence in action
4 ^ 2       -- [ans: 16] Special exponent operator
3 * (2+4)   -- [ans: 18] Grouping using parenthesis
17 - -3     -- [ans: 20] Both unary and binary minus
4 + -3^2    -- [ans: -5] Exponent before unary minus
1 > 2       -- [ans: false] A simple boolean expression
```

## Operators

Pinky implements a small set of both *unary* and *binary* operators.

### Arithmetic operators

```pinky
x + y   -- Addition
x - y   -- Subtraction
x * y   -- Multiplication
x / y   -- Division
x % y   -- Modulo
x ^ y   -- Exponent
-x      -- Unary minus
```

### Comparison operators

Comparison operators in Pinky can be used to compare *numbers* and *strings*.

```pinky
x > y     -- greater than
x < y     -- less than
x >= y    -- greater or equal
x <= y    -- less or equal
x == y    -- equal
x ~= y    -- not equal
```

### Logical operators

There are three logical operators in Pinky: *and*, *or*, and *not*.

```pinky
x and y   -- Logical AND
x or y    -- Logical OR
~x        -- Logical negation
```

Both logical *and* and logical *or* must be implemented using [short-circuit](https://en.wikipedia.org/wiki/Short-circuit_evaluation), where the second argument is evaluated only if the first argument does not suffice to determine the value of the expression:

- If the first operand of the `AND` evaluates to `false`, the overall result is `false`.
- If the first argument of the `OR` evaluates to `true`, the overall result is `true`.

## Print

You can print a value to the standard output using the keywords `print` and `println`.

```pinky
print "Hello, world!"  -- Outputs the value of an expression
println x              -- Prints a value and add a break line at the end
```

## Conditionals

You can use `if` statements to control the flow of your program. The syntax of conditionals in Pinky is very similar to other programming languages.

```pinky
if x > 10 then
  println "Consequence block"
else
  println "Alternative block"
end
```

The test condition is always a boolean. Also, different than C-like languages, it is not mandatory to wrap your test condition between parentheses.

## Loops

The two options of loop statements in Pinky are `while` and `for`.

```pinky
i := 1
while i <= 10 do
  println i
  i := i + 1
end
```

For loops require a start and an end expression.

```pinky
for i := 1, 10 do
  println i
end
```

You can also provide an (optional) `step` value to be used as increment/decrement.

```pinky
for i := 1, 10, 2 do
  println i
end
```

## Functions

Functions can be declared using the keyword `func`.

```pinky
func say(msg)
  print msg
end
```

Functions can (optionally) return a value to the caller using the keyword `ret`.

```pinky
func pow(base, exponent)
  ret base^exponent
end
```

Recursive function calls are also permitted in Pinky.

```pinky
func factorial(n)
  if n == 1 then
    ret 1
  end
  ret n * factorial(n - 1)
end

print factorial(5) --> 120
```

## Locals

You can force a variable to be declared as *local* in the current environment, which will [shadow](https://en.wikipedia.org/wiki/Variable_shadowing) any previous declaration of that identifier until the end of the current block scope. To assign a local variable, simply use the keyword `local` in front of the new assignment.

```pinky
x := 0
i := 1
while i >= 10 do
  local x := 999 --> shadowing the previous x
  print x
  i := i + 1
end
```

## Precedence and Associativity

Operators in different expressions can have higher or lower *precedence* and *associate* from left or right. The full precedence table, from highest to lowest, is:

| Prec | Operator | Description | Associates |
|------|----------|-------------|------------|
| 1 | `()` | Parentheses | Left |
| 2 | `^` | Exponent | Right |
| 3 | `-` `~` | Unary minus, logical negation | Right |
| 4 | `%` | Modulo | Left |
| 5 | `*` `/` | Multiplication, division | Left |
| 6 | `+` `-` | Addition, subtraction | Left |
| 7 | `<` `<=` `>` `>=` | Comparison | Left |
| 8 | `==` `~=` | Equality | Left |
| 9 | `and` | Logical and | Left |
| 10 | `or` | Logical or | Left |
| 11 | `:=` | Assignment | Right |

---

[Grammar →](grammar.md)
