# Pinky

**a toy scripting language to teach about compilers**

### Reference

- [Syntax](syntax.md)
- [Grammar](grammar.md)

---

## Pinky is an extremely simple scripting language that is mostly used by beginners when writing their first compiler implementation.

---

Pinky is the perfect *toy* language for those who are just starting their journey into learning about compilers & interpreters. The language is ridiculously small, allowing students to really focus on *compiler concepts* instead of hipster language features.

Think of a procedural language with a tiny Lua-like [syntax](syntax.md).

```pinky
x := 0
pi := 3.141592
name := 'Pinky'

-----------------------------------------------
-- Find the max value between two numbers
-----------------------------------------------
func max(a, b)
  if a > b then
    ret a
  end
  ret b
end

-----------------------------------------------
-- Compute the factorial of a number
-----------------------------------------------
func factorial(n)
  if n <= 1 then
    ret 1
  else
    ret n * factorial(n - 1)
  end
end

-----------------------------------------------
-- Start procedure
-----------------------------------------------
func main()
  i := 0
  while i <= 10 do
    print(i)
    i := i + 1
  end
  for i := 1, 10 do
    print(factorial(i))
  end
end

main()
```

- **Extremely small.** The language is kept simple by design and includes just the absolute minimum you need to develop a working compiler in just a few lines of code. You can probably implement an interpreter for the whole language in just a few hours.

- **Procedural.** Pinky avoids implementation complexity and focus on being a procedural scripting language. Execution of statements is linear and modularization is achieved by using procedures and functions.

- **Dynamically typed.** The type of a variable in Pinky is assigned at runtime based on its value. The core language offers just three primitive types: *number*, *string*, and *bool*.

- **EBNF grammar.** Pinky's grammar is very simple and it is fully documented using EBNF notation. Some programmers might prefer to use PEG, but we've decided to go with EBNF given the abundant number of resources out there on the topic.

- **Extensible.** The language invites students to tweak its initial design to add more features as they evolve in their learning journey. Many students end up changing Pinky to include static types, classes, inheritance, closures, etc.

- **Implementation-agnostic.** You can choose the type of implementation you want for Pinky. Some students prefer to run Pinky code using a tree-walking interpreter, others choose to generate bytecode that runs on a VM, while others might even prefer to target IR and translate Pinky instructions to execute on actual hardware.

---
