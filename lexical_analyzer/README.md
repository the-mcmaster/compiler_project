# Lexical Analyzer

The first phase of a compiler front-end for a minimal C-like
language. Tokenizes raw source text into a typed stream of
lexemes, which are consumed downstream by the Syntactical
Analyzer.

## Assumptions

1. All literals are categorized as an integer first, then
   promoted to a float.
2. There can be any whitespace after any valid token.
3. Symbol tokens are always 1 character long.
4. `int`, `float`, and `return` are reserved and cannot be
   used as identifiers.
5. Whitespace and symbols will always terminate a token.
6. Whitespace can be included between any two tokens.

## Dependencies

Relies only on the Rust standard library.

## Crate Organization

### High Level Overview

This crate is split into two parts: a **binary** part and a
**library** part, which is reflected in `Cargo.toml`.

**Note: ~80% of the codebase lives in `lexer.rs`.**

```
Lexical-Analyzer
|_ src
|   |\ lib.rs    <-|
|   |              |
|   |\ io.rs     <-|--- Library
|   |              |
|   |\ lexer.rs  <-|
|   |
|    \ main.rs <-------- Binary
|
|\ Cargo.toml
|
|\ Cargo.lock
|
 \ README.md
```

### Library

The library is split into two modules:
- `io.rs`: All IO-related functionality.
- `lexer.rs`: All lexical analysis functionality, structs,
  and enums.

The core of the library is `StateMachine`'s `.tick(...)`
method inside `lexer.rs` — the state machine driver that
processes the input file byte by byte. The entrypoint into
the library is `get_lexemes()`.

### Binary

`main.rs` is intentionally small. It calls `get_lexemes()`
on the provided input file and prints the results.