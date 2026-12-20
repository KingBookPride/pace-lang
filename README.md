[English](README.md) | [简体中文](README.zh-CN.md)

# Pace: Indentation-Sensitive, Memory-Aware Scripting (C++17)

> Current version: **v0.5.0**

**Contents:** [What is Pace?](#what-is-pace) · [Quick Start](#quick-start) · [Language Guide](#language-guide) · [Reference](#reference) · [Design Decisions](#design-decisions) · [Not Implemented](#not-implemented) · [Known Limitations](#known-limitations) · [Project Layout](#project-layout) · [License](#license)

## What is Pace?

Pace is an indentation-sensitive scripting language with no parenthesized statement syntax. It combines explicit strong typing with `automatic`, and provides 1-based multidimensional arrays that grow automatically instead of raising out-of-bounds errors. Per-variable memory budgets and read-only introspection make resource use explicit. This repository contains the C++17 interpreter for `.pace` source files.

**Highlights**

- Indentation-sensitive, parenthesis-free statements with deterministic diagnostics.
- Strong explicit types plus `automatic` values.
- Multidimensional arrays with automatic growth and deep-copy value semantics.
- Per-variable memory budgets with atomic over-limit rollback.
- Structured control flow, functions, aliases, and iteration value passing.
- Read-only `_size` / `_quantity` introspection without hidden array growth.

### Hello World

The complete program in [`examples/hello.pace`](examples/hello.pace) is:

```pace
function main
  output "Hello, Pace!\n"
```

Run it with `.\pace.exe run examples\hello.pace`. Output:

```text
Hello, Pace!
```

## Quick Start

### Build

```powershell
.\build.ps1            # build (-std=c++17 -Wall -Wextra -pedantic)
.\build.ps1 -Debug     # debug build (-g -O0)
.\build.ps1 -Sanitize  # try ASan (-fsanitize=address); falls back to -Debug when unavailable
```

The output is `pace.exe` in the repository root. The implementation platform is Windows and C++17 only.

### Run

```powershell
.\pace.exe run <file.pace>
```

| Exit code | Meaning |
| --- | --- |
| `0` | Finished normally, or the program exited via `exit` |
| `1` | Lexer, parser, parse-time semantic, or runtime error; see [Reference](#reference) for diagnostics |
| `2` | CLI usage error: missing subcommand, subcommand is not `run`, missing file, extra arguments, or file not found |

Examples:

```powershell
.\pace.exe run examples\hello.pace
.\pace.exe run examples\demo.pace
.\pace.exe run examples\loop_and_exit.pace
.\pace.exe run examples\memory_budget.pace
```

### Tests

```powershell
.\run_tests.ps1
# or
python tests\run_tests.py
# specify interpreter / filter cases
python tests\run_tests.py --exe .\pace.exe --filter input
```

Cases live under `tests/cases/<name>/`:

| File | Meaning |
| --- | --- |
| `main.pace` | Required; the program under test |
| `input.txt` | Optional; stdin |
| `expected.out` | Optional; exact stdout match, with CRLF/LF normalized and BOM ignored |
| `expected.err_contains` | Optional; every non-empty line must appear as a substring on some stderr line, independent of order |
| `expected.exit` | Required; expected exit code |
| `expected.warning` | Optional; requires at least one stderr line matching `file:line:col: warning: ` |

- Stdout is compared exactly after the normalization above, and each case times out after 10 seconds.
- Error cases (`expected.exit` = `1`) additionally require at least one stderr line matching `file:line:col: 错误: `.
- Warning cases require the `expected.warning` match, exact stdout, and exit code `0`.
- Runtime memory-limit warnings are asserted through `expected.err_contains`; their exact text is defined in [Memory limits](#memory-limits).
- There are currently **95** cases: **45 positive, 48 error, 2 warning**.

## Language Guide

### Program structure

A program contains `function` declarations, and execution starts at the parameterless `main` function. Indentation uses spaces with a consistent indent unit and produces INDENT/DEDENT tokens; tabs are errors. Scope is bounded by functions: `if` and `repeat` do not introduce new scopes. A control statement immediately followed by a statement at the same column is treated as having an empty block.

### Comments

`\note ... \note` starts and ends a comment. Comments may span lines and are inactive inside strings; an unclosed comment is an error. String escapes, including literal `\n` newlines, are described in [Values and types](#values-and-types).

### Values and types

Pace provides `integer`, `float`, `boolean`, `string`, and `automatic`. Booleans are written `true` and `false`; strings support escapes including `\n` for a newline. Float formatting uses the shortest round-trippable representation and appends `.0` to integral values.

Explicitly typed variables enforce their declared type, while `automatic` accepts values without a fixed scalar type. Conversion from float to integer requires a zero fractional part within int64 range; truncation is not performed, and `string → boolean` is an error.

### Variables

The variable state machine uses `initialize`, `reassign`, `free`, `delete`, and `automatic`. An initializer may be omitted: `initialize integer a` and `initialize automatic b` both declare a variable in the no-value state. Such a variable must be assigned through `reassign` or `input` before use; otherwise a "not yet assigned" error is raised. `free` returns a variable to that state, while `delete` removes the variable.

Pace is strictly typed: every declaration in a multi-variable `initialize` must carry its own type keyword. For example, `initialize integer a limit 1024, integer b limit 128` is valid; omitting the second `integer` is a `缺少类型声明` parse error. Attributes cannot be declaration or mutation targets; the complete rule is in [Introspection](#introspection).

### Expressions

From lowest to highest, precedence is:

| Precedence | Operators | Rule |
| --- | --- | --- |
| 1 | `and`, `or` | Same level, left-associative, short-circuit |
| 2 | `not` | Binds to comparisons |
| 3 | Comparisons | Chaining is forbidden |
| 4 | `+`, `-` | Addition and subtraction |
| 5 | `*`, `/` | Multiplication and division |
| 6 | Unary `-` | Numeric negation |
| 7 | Primary | Literals, references, calls, attributes, and parenthesized expressions |

Integer `+ - *` overflow is checked. `/` always returns double and division by zero is an error; floating-point `inf` is also an error. Numbers may be mixed in comparisons and are promoted to double, but strings compare only with strings and booleans only with booleans; other type mismatches error.

String `+` concatenates `string + string`, so `"a" + "b"` produces `"ab"`. `string + integer` and `integer + string` raise a type-mismatch error, including when an `automatic` variable currently holds a string.

### Control flow

`if` / `otherwise` selects blocks and `repeat` repeats a block. `exit N` exits `N` levels: the function body counts as level 1, and each enclosing `if` or `repeat` adds one level.

`next expr1, expr2, ...` evaluates one or more comma-separated expressions, abandons the rest of the current `repeat` iteration, and passes those values to the next round, like `continue` with a payload. It is valid only lexically inside a `repeat`, including `if` / `otherwise` blocks nested within it.

`obtain <index>` or `obtain <index> : <default>` reads a 1-based value passed by the previous round's `next` in the nearest `repeat`. The index must evaluate to a positive integer without coercion: `0`, negative values, and `1.5` are errors. A missing slot returns the default; without a default it is an error. The default is evaluated lazily only when the slot was not supplied. The first round has no values, and a round that ends naturally clears the passed values.

### Functions

Functions use `function`, `invoke`, and `return`. Parameters are comma-separated, as in `function add a, b`. Signatures are pre-scanned, so forward references work; argument counts are checked at parse time, including for forward references. Parameter, variable, and alias name conflicts are checked.

`invoke` arguments are comma-separated primaries. Group an argument that needs `+ -` or similar, for example `invoke fib (n - 1)`; writing `invoke fib n - 1` is parsed as `(invoke fib n) - 1`.

Aliases use `alias <command> <new-name>`: the first word is the built-in command being replaced and the second is its new name. For example, `alias output say` makes `say` an alias of `output`. `alias` is allowed only at the top level of a function body, and chaining is forbidden: an alias cannot be re-aliased.

### Arrays

Array literals use `[expr, ...]` and `_` introduces dimensions or subscripts. `initialize integer a_2 []` declares a 2-D array, `initialize float d_0 3.5` declares a scalar, and `reassign a_1_1 99` writes one cell. Without a dimension suffix, dimensions are inferred from the literal's maximum nesting depth; `_0` means scalar. Ordinary identifiers must not contain `_`.

Dimensions are fixed after `initialize`, including for `automatic`. An empty `[]` can represent a shell of any required positive dimension, but changing dimensions or switching between scalar and array is a dimension error. Non-empty branches must have the same nesting depth; lengths may differ.

Indices are 1-based and must evaluate to a positive integer or a positive float with zero fractional part. `0`, negative values, `1.5`, strings, booleans, and more indices than the object's declared dimension are errors. Bare identifier indices are accepted: `a_i` is exactly `a_(i)`, and `a_i_j` is `a_(i)_(j)`. Each `_` consumes exactly one token—an identifier, integer/float literal, or parenthesized expression—so `a_i + 1` parses as `(a_i) + 1`. A keyword after `_`, other than `size` / `quantity`, raises `'_' 后只允许下标或属性 size/quantity`.

Arrays never raise out-of-bounds errors. Reading or writing `a_5`, `a_(i+1)`, or `b_1_2` materializes the missing path; skipped cells remain Pace's native `unassigned` state rather than receiving default values. Reading a missing leaf raises an unassigned error until it is written, while missing intermediate paths and partial subscripts produce empty subarrays. Memory-budget interactions are defined in [Memory limits](#memory-limits).

Arrays have deep-copy value semantics on assignment, nesting, function arguments, return values, and `next` / `obtain`; modifying a copy never affects the source. Output uses forms such as `[1, true, "hello"]` and `[1, [2, "p"], true]`, with strings quoted and unassigned holes rendered as `unassigned`. `input` supports scalars and full leaf elements such as `input a_5`, but not whole arrays or subarrays.

### Memory limits

A declaration may end with `limit <expr>`, for example `initialize integer a limit 1024` or `initialize integer a 5 limit 1024`. The expression is evaluated at run time and has three validation ranges:

| Value | Result |
| --- | --- |
| `<= 0`, or a float with a nonzero fractional part | `limit 必须求值为正整数（或小数部分为 0 的正浮点数）` |
| Greater than `0` and less than `64` | `limit 不能小于 64 bit（变量本身占用 64 bit 槽位）` |
| At least `64` | Accepted |

The cap is a permanent per-variable property measured in bits and is never shared. `automatic` and `free` preserve it; `delete` removes it with the variable. Re-initializing the same name in the same frame creates a fresh variable with the new or absent limit. Omitting `limit` means unlimited through an internal `0` sentinel that is not a writable language value. Function parameters and variables declared without `limit` are unbounded; this is a logical per-variable budget, not a process-wide cap. The single memory-estimation formula is in [Reference](#reference).

Before any operation that can grow a variable—`initialize`, whole-variable `reassign`, `input`, or automatic path growth for array writes and reads—the interpreter computes the post-operation estimate. If it exceeds the cap, the operation is skipped atomically: no value changes and no half-built shell remains. It prints the following line to stderr, without a `file:line:col` prefix, and continues with the next statement. Warnings are never deduplicated.

```text
Warning: 变量 '<name>' 超出内存限制 <limit> bit，操作被跳过。
```

An over-limit `initialize` does not store its initial value: it keeps an empty dimension shell when that shell fits, otherwise it degrades to the no-value state, and prints the warning. Deep copies obey the destination cap, so `reassign b a` is skipped if copying `a` would exceed `b`'s limit. `input` consumes its line before the check, so a skipped assignment still advances the input stream.

Reading an array also materializes missing paths. If that growth would exceed the cap, growth is skipped with the same warning: a missing leaf read then raises the usual unassigned error, while a partial subarray read still returns an empty array without modifying the variable.

For every limited variable, `a_size <= limit` is an invariant, so `a_size > limit` is always false. Compare against an explicit budget instead, for example `if a_size > 8192`. Attribute evaluation itself is defined in [Introspection](#introspection).

### Introspection

The read-only attributes `_size` and `_quantity` may terminate a suffix chain, as in `a_size`, `a_1_2_size`, and `a_1_quantity`. An attribute may appear only once and only at the end; `a_size_1`, `a_size_size`, and `a_1_size_2` raise `属性必须位于下标链末尾`.

`_size` returns the current value's `estimateValueBits` in **bits**, clamped to `INT64_MAX`; the formula is defined in [Reference](#reference). `_quantity` returns `1` for an assigned scalar, `0` for `unassigned`, and for an array the number of direct children whose quantity is greater than `0`:

| Value | `_quantity` | `_size` |
| --- | --- | --- |
| `[1, 2]` | 2 | 192 |
| `[[1], []]` | 1 | 256 |
| `[[], []]` | 0 | 192 |
| `[[]]` | 0 | 128 |
| `[[[1,2],[3,4]], [[5,6]], []]` | 2 | 832 |

Attribute reads are strictly non-mutating. When `a_5` is missing, `a_5_size` returns `64` and `a_5_quantity` returns `0`, while `a` remains untouched with no automatic expansion. The normal dimension checks in [Arrays](#arrays) still apply.

Attributes are rvalues and cannot be assignment or declaration targets. All six target positions—`reassign a_size 1`, `input a_size`, `free a_size`, `delete a_size`, `initialize integer a_size 1`, and `automatic a_size`—raise `属性 '_size' 是只读的，不能作为赋值或声明目标`; `_quantity` uses the same message with its own name.

Units are **bits**, not bytes: `output a_size / 8` prints the byte count. A 3-character string is `64 + 3 × 16 = 112` bit (14 bytes), and an `integer` is 64 bit (8 bytes).

## Reference

**Keywords and built-in commands**

- Types and values: `integer`, `float`, `boolean`, `string`, `automatic`, `true`, `false`.
- Variables: `initialize`, `reassign`, `free`, `delete`, `automatic`, `limit`.
- Statements and functions: `function`, `output`, `input`, `repeat`, `if`, `otherwise`, `exit`, `next`, `return`, `invoke`, `alias`.
- Expressions and attributes: `and`, `or`, `not`, `obtain`, `size`, `quantity`.

`size` and `quantity` are hard keywords with no soft reservation or warning fallback. They cannot be variable, function, parameter, or alias names; such use raises `关键字不能作为标识符`.

**Diagnostics and exit status**

Language errors are written to stderr as `file:line:col: 错误: message` and exit with code `1`. General warnings are written to stderr as `file:line:col: warning: message` and do not affect the exit code. The memory-limit warning is the prefix-free exception documented in [Memory limits](#memory-limits). CLI and normal exit codes are listed in [Run](#run).

**Memory estimation formula**

| Item | Estimated bits |
| --- | --- |
| `integer`, `float`, `boolean`, or `unassigned` slot | `64` |
| Array node at every level | `64` |
| `string` slot | `64 + 16 × character count`, with characters counted as UTF-8 code points |

Array estimates recursively add the node overhead and every element. Unassigned holes created by automatic growth therefore count as 64-bit slots, and a root variable in the no-value state also counts as one 64-bit slot. `_size` and limit enforcement share this `estimateValueBits` calculation.

## Design Decisions

| Area | Decision |
| --- | --- |
| Platform | Supported targets and build options are defined in [Build](#build). |
| Blocks and scope | Empty-block and function-only scope rules are defined in [Program structure](#program-structure). |
| Numeric semantics | Conversion, overflow, comparison, and string rules are defined in [Expressions](#expressions) and [Values and types](#values-and-types). |
| Invocation | Invocation checks and forward-reference behavior are defined in [Functions](#functions). |
| CLI and diagnostics | The command and exit codes are in [Run](#run); diagnostic formats are in [Reference](#reference). |
| Memory | The budget model and mutation behavior are defined in [Memory limits](#memory-limits). |
| Introspection | Read-only attribute evaluation is defined in [Introspection](#introspection). |

## Not Implemented

REPL, formatter, LSP, scientific notation, hexadecimal literals, `else if`, parameter type annotations, chained aliases.

## Known Limitations

- An empty `repeat`, or a `repeat` with no exit path, loops forever. There is no runtime termination detection, so the programmer must guarantee termination.

## Project Layout

| Path | Purpose |
| --- | --- |
| `src/` | C++17 lexer, parser, AST, values, environment, and interpreter |
| `tests/` | Test runners, memory-mode driver, smoke tests, and `tests/cases/` fixtures |
| `examples/` | Runnable `.pace` examples, including `hello.pace` and `memory_budget.pace` |
| `build.ps1` | Builds `pace.exe` with normal, debug, or sanitizer options |
| `run_tests.ps1` | Forwards arguments to `tests/run_tests.py` |

## License

Pace is released under the MIT License. See [`LICENSE`](LICENSE).
