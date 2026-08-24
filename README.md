# Monkey Interpreter
![Go Test](https://github.com/Huang131/monkey-go-study/actions/workflows/go.yml/badge.svg)
![Go Version](https://img.shields.io/badge/Go-1.24-00ADD8?logo=go)
![License](https://img.shields.io/badge/License-MIT-blue.svg)
[![中文](https://img.shields.io/badge/中文-README-red)](README.zh-CN.md)

A Monkey language interpreter implemented in Go.

> This project is derived from Thorsten Ball's classic book **Writing An Interpreter In Go**.
> Build a complete Monkey‑language interpreter from scratch, covering three core modules: lexical analysis, syntax parsing, and recursive evaluation.

## Project Structure
```
monkey-go-study/
├── ast/           # AST node definitions (Statement, Expression interfaces)
├── evaluator/     # Recursive evaluator, traverses AST for execution
│   ├── evaluator.go   # Core evaluation logic
│   └── builtins.go    # Built‑in functions (len/first/last/rest/push/puts)
├── lexer/         # Lexer, tokenizes source code into token stream
├── object/        # Runtime objects (Integer, Boolean, String, Array, Hash, Function, etc.)
├── parser/        # Syntax parser, Pratt Parser implementation
├── repl/          # Interactive REPL entrypoint
├── token/         # Token type definitions
├── main.go        # Application entrypoint with debug commands
├── main_test.go   # Entrypoint tests
└── Makefile       # Build scripts
```

## Quick Start

### Interactive REPL
```bash
go run main.go
# or
make run
```

```monkey
>> let add = fn(x, y) { x + y };
>> add(2, 3)
5
>> let fib = fn(x) {
>>   if (x < 2) { return x }
>>   return fib(x-1) + fib(x-2)
>> };
>> fib(10)
55
```

### Debug Commands
```bash
go run main.go --lex    # Lexer debug: print token stream
go run main.go --parse  # Parser debug: print AST structure
go run main.go --eval   # Evaluate debug: full pipeline Lexer → Parser → Evaluator
```

### Run Tests
```bash
make test     # Run all unit tests
make bench    # Run benchmark suite
```

## Language Features

| Feature | Example |
|---|---|
| **Variable binding** | `let x = 5;` |
| **Integer arithmetic** | `+`, `-`, `*`, `/` |
| **Boolean operations** | `true`, `false`, `!`, `==`, `!=`, `<`, `>` |
| **Conditionals** | `if (x > 0) { x } else { -x }` |
| **Function definition** | `let add = fn(a, b) { a + b };` |
| **Function invocation** | `add(1, 2)` → `3` |
| **Closures** | Capture environment at definition time |
| **Recursion** | Recursive function calls supported |
| **Return statement** | `return x + 1;` |
| **Strings** | `"Hello" + " " + "World!"` → `"Hello World!"` |
| **Arrays** | `[1, 2, 3]`, `arr[0]` |
| **Hash tables** | `{"name": "Tom", "age": 25}` |
| **Built‑in functions** | `len()`, `first()`, `last()`, `rest()`, `push()`, `puts()` |

## Full Capabilities Checklist
A fully‑featured tree‑walk interpreter:
- ✅ Arithmetic, comparison and logical expressions
- ✅ Variable binding via `let`
- ✅ Function definition & invocation
- ✅ Higher‑order functions for functional programming
- ✅ Closures with lexical environment capture
- ✅ Runtime types: `Integer`, `Boolean`, `String`, `Array`, `Hash`
- ✅ Built‑in functions: `len`, `first`, `last`, `rest`, `push`, `puts`
- ✅ Interactive REPL terminal

## Four‑Layer Architecture
```
┌──────────────────────────────────────────────────────┐
│                    Source Text                       │
│              let x = "hello"; arr[0];                │
└──────────────────────┬───────────────────────────────┘
                       ▼
┌──────────────────────────────────────────────────────┐
│  Layer 1: Lexer                                      │
│  Convert source text into stream of semantic Tokens   │
│  LET → IDENT "x" → ASSIGN → STRING "hello"           │
└──────────────────────┬───────────────────────────────┘
                       ▼
┌──────────────────────────────────────────────────────┐
│  Layer 2: AST (Abstract Syntax Tree)                  │
│  Organize tokens into tree structure representing syntax │
│  LetStatement{ Name: Identifier, Value: StringLiteral }│
└──────────────────────┬───────────────────────────────┘
                       ▼
┌──────────────────────────────────────────────────────┐
│  Layer 3: Object (Runtime Value Model)                │
│  Values participating in computation, wrapping Go types │
│  object.String{Value: "hello"}, object.Array{...}    │
└──────────────────────┬───────────────────────────────┘
                       ▼
┌──────────────────────────────────────────────────────┐
│  Layer 4: Evaluator (Recursive Tree‑walk)            │
│  Traverse AST and produce runtime Objects             │
│  Eval(StringLiteral) → object.String{Value: "hello"} │
└──────────────────────────────────────────────────────┘
```

## Built‑in Functions Reference

| Function | Description | Example |
|---|---|---|
| `len(x)` | Return length of string / array | `len("hello")` → `5` |
| `first(arr)` | Return first element of array | `first([1,2,3])` → `1` |
| `last(arr)` | Return last element of array | `last([1,2,3])` → `3` |
| `rest(arr)` | Return new array without first element | `rest([1,2,3])` → `[2, 3]` |
| `push(arr, x)` | Append element, return new immutable array | `push([1,2], 3)` → `[1, 2, 3]` |
| `puts(x)` | Print value, return null | `puts("hello")` → `null` |

> All array operations are immutable: `rest` and `push` produce new arrays without mutating input.

## Learning Roadmap

Documentation is located under `doc/`. Follow chapters in sequence:

| Chapter | Topic | Core Concepts |
|---|---|---|
| [01_Lexer.md](doc/01_Lexer.md) | Lexical analysis & tokenization | Token, readChar, peekChar |
| [02_Parser.md](doc/02_Parser.md) | Pratt‑Parser syntax parsing | precedence, prefix / infix parse functions |
| [03_Evaluator.md](doc/03_Evaluator.md) | Recursive evaluation & closure | Environment, extendFunctionEnv, unwrapReturnValue |
| [04_String_Array_Hash_Builtins.md](doc/04_String_Array_Hash_Builtins.md) | Strings, arrays, hashes, built‑ins | HashKey, Builtin, Hashable interface |

## Design Notes

### Why Separate Four Layers?

| Layer | Responsibility | Purpose |
|---|---|---|
| Token | Text segmentation | Split raw source into minimal semantic units |
| AST | Syntax structure | Represent program syntax as tree nodes |
| Object | Runtime value model | Hold data for computation at runtime |
| Evaluator | Execution semantics | Traverse AST and compute runtime objects |

Separation keeps each layer focused and testable; adding new language features requires corresponding changes in each component.

### Nature of Built‑in Functions
Built‑ins are Go functions wrapped as `object.Object`. They are dispatched inside the evaluator when evaluating call expressions.

```go
// Built‑in function runtime object
type Builtin struct {
    Fn BuiltinFunction  // Underlying Go function
}

// Identifier resolution order: variable lookup → built‑in lookup
func evalIdentifier(node *ast.Identifier, env *object.Environment) object.Object {
    val, ok := env.Get(node.Value)
    if ok {
        return val
    }
    if builtin, ok := getBuiltin(node.Value); ok {
        return builtin
    }
    return newError("identifier not found: %s", node.Value)
}
```

### HashKey Design
Go map keys require comparable types, but Monkey runtime values are pointer objects. The `HashKey` abstraction solves hash collisions for different object types.

```go
type HashKey struct {
    Type  ObjectType  // Distinguish value types to avoid cross‑type hash collision
    Value uint64      // FNV‑1a hash digest
}

type Hashable interface {
    HashKey() HashKey
}
```

## References
- [Writing An Interpreter In Go](https://interpreterbook.com/) - Thorsten Ball
- [Writing A Compiler In Go](https://compilerbook.com/) - Thorsten Ball