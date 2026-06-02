# Syntactical Analysis

This Rust crate features the syntactical analyzer built
upon the lexical analyzer.

# Crate Organization

## Parse Trait

This library heavily relies on the `Parse` trait. This trait is not `dyn-safe` purposely. This forces any syntax to have a static type definition.

### High Level Overview

This crate is split into two parts: a **binary** part and a **library** part, which is reflected in `Cargo.toml`.

```
syntactical_analyzer
|\_ src
|   |\_ lib.rs            <-|
|   |                       |
|   |\_ modulars.rs       <-|--- Library
|   |                       |
|   |\_ non_terminals.rs  <-|
|   |                       |
|   |\_ terminals.rs      <-|
|   |
|   \_ main.rs <------------- Binary
|
|_ Cargo.toml
|
|_ Cargo.lock
|
|_ README.md
```

## Library

The library is split into three modules:
- `terminals.rs`: All terminal parse types
- `non_terminals.rs`: All composite parse types (built off of
  the terminal primitives).
- `modulars.rs`: Handles special list-like BNF grammars.

### Parse Trait

The library heavily relies on the `Parse` trait. This trait is
deliberately not `dyn-safe`. This forces any syntax to have a
static type definition, favoring compile-time type resolution
over runtime flexibility.

## Binary

The binary is simply `main.rs`, and is intentionally small.
After retrieving lexemes from the input file, it attempts to
parse the token stream.

If successful, it prints the parse tree.

If it fails, it prints an error message and exits.