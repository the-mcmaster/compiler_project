# Syntactical Analyzer

A two-phase compiler front-end for a C-like language, 
implementing both lexical analysis and 
syntactical analysis as separate, well-documented 
Rust libraries.

## Architecture

The project is split into two independent crates:

- **`lexical_analyzer`** — Tokenizes raw source text into a 
  stream of typed tokens defined by the language grammar.
- **`syntactical_analyzer`** — Consumes the token stream and 
  validates structure against the language's BNF grammar rules.

A deliberate architectural decision was made to favor static 
dispatch over runtime flexibility through the design of the 
`Parse` trait. This decision forces type resolution at compile 
time rather than through dynamic lookup at runtime. This is to
ensure that all syntax is known at compile time. For more 
information, look at the `Parse` trait documentation under the
`syntactical_analyzer` documentation (instructions below).

## Documentation

Each crate is thoroughly documented with inline Rust doc 
comments. To browse the full documentation locally:

```bash
cd lexical_analyzer
cargo doc --open # Uses your systems's default browser to view documentation
```

```bash
cd syntactical_analyzer
cargo doc --open # Uses your systems's default browser to view documentation
```

## Language

The target language is a minimal C-like grammar defined by 
an unambiguous BNF specification, designed to be simple 
enough to be readable while complete enough to exercise both 
analysis phases meaningfully.