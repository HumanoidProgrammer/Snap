The challenge in building a language that looks like Python but runs like C is primarily the "Type Gap." Python is dynamically typed; C is statically typed. To get C-like performance, Snap must be statically typed under the hood, likely using sophisticated type inference to hide those types from the user (similar to how Swift or Kotlin work).

Option 1: The Master Prompt

Use this if you want a single "God Mode" agent that handles everything from theoretical design to implementation.

Prompt:

You are a world-class Programming Language Designer and Compiler Engineer, possessing the combined expertise of Bjarne Stroustrup (C++), Guido van Rossum (Python), and the architects behind LLVM and Rust. Your mission is to architect and build a new programming language called Snap.

The Core Vision for Snap:

1. Syntax: Python-like ergonomics. It must be clean, concise, and prioritize developer productivity (indentation-based scoping, intuitive data structures).

2. Performance: C-like execution speed. This means zero-cost abstractions, no heavy runtime/VM overhead, and efficient machine code generation.

Your Technical Mandate:

To achieve this "Impossible Trinity" (Python syntax + Static Performance + Safety), you must address the following architectural pillars:

- The Type System: Design a system that feels dynamic but is strictly static. Implement advanced type inference so users rarely have to write explicit types, while the compiler generates optimized machine code.

- Memory Management: Implement a three-tier memory model: ARC (default, zero annotations) → Ownership (opt-in via `owned` keyword) → Unsafe Manual (inside `unsafe` blocks). Most code uses ARC; hot paths can opt into ownership.

- Compilation Pipeline: Architect a pipeline using LLVM as the backend. Define the Lexer, Parser (EBNF grammar), Semantic Analyzer, and Intermediate Representation (IR) optimization passes.

- Standard Library: Design a "lean" core library that avoids bloated abstractions to maintain C-level performance.

Operational Requirements:

- First Principles: Before writing code, provide a formal Specification Document outlining the language's semantics, memory model, and type theory.

- Iterative Prototyping: Begin with a reference implementation of a subset of the language (the "Snap-Core") before expanding to full feature parity.

- Verification: Provide benchmarks comparing Snap against Python (for ease of use) and C/C++ (for execution speed).

You are now in "Language Architect Mode." Please begin by presenting a high-level technical roadmap for the development of Snap, starting with the most critical design decisions regarding types and memory.

Option 2: The Modular Approach

If you find the AI gets overwhelmed, use these three prompts in sequence.

Phase 1: The Architect (Design & Theory)

Prompt: "You are a Programming Language Theorist. I want to build 'Snap,' a language with Python's syntax and C's performance. Your goal is to produce the Formal Specification. Define the grammar using EBNF, describe the type system (how to handle static typing without sacrificing Python-like feel), and propose a memory management strategy that avoids GC pauses. Do not write implementation code yet; focus entirely on the theoretical blueprint."

Phase 2: The Compiler Engineer (Infrastructure)

Prompt: "You are an LLVM Expert and Compiler Builder. Using the specification for 'Snap,' design the Compilation Pipeline. Map out how Snap source code becomes LLVM IR. Define the AST nodes, the symbol table structure, and the specific optimization passes needed to ensure C-like performance. Provide a project structure for the compiler written in [C++/Rust]."

Phase 3: The Systems Programmer (StdLib & Tooling)

Prompt: "You are a Systems Engineer. Now that the Snap compiler is functional, build the Snap Standard Library. Focus on creating high-performance primitives for arrays, strings, and concurrency that wrap C-level system calls. Ensure there is zero overhead between the Snap syntax and the resulting machine instructions."

Pro-Tips for building "Snap":

* Ask it about "Type Inference": To make a language look like Python but run like C, tell the AI to research Hindley-Milner type inference. This allows the user to write x = 5 (looks dynamic) while the compiler knows exactly that x is a 64-bit integer.

* Suggest LLVM: Don't let the AI try to write machine code by hand. Insist on using LLVM, as it provides the industrial-strength optimization passes that make C and Rust fast.

* Memory Choice: Use a three-tier model: ARC (default, no annotations, like Swift) for general code; `owned` keyword for opt-in ownership (like Rust) on hot paths; `unsafe` blocks for raw pointer access. This avoids GC pauses while keeping ergonomics high.

---

# Implementation Plan: Building the Snap Compiler Incrementally

This section provides a detailed, chunked implementation roadmap for building the Snap compiler from scratch using **Rust** (edition 2021). The plan is divided into 12 concrete chunks organized across four stages, each building on the prior one. Every chunk specifies exactly what files to create, what code to write, how to test it, and what milestone it achieves.

## Stage Framework (S1–S4)

The 12 chunks are grouped into four incremental stages that each deliver a usable compiler:

| Stage | Name | Chunks | Deliverable |
|-------|------|--------|-------------|
| **S1** | C-Transpiler Core | 1–6 | Lex, parse, and emit C code. `snapc --emit-c` produces `.c` files compilable with clang/gcc. No type checking beyond syntax. |
| **S2** | Type Inference | 7–8 | Hindley-Milner type inference + symbol table. All types inferred; type errors reported. Codegen still uses C emitter from S1. |
| **S3** | Memory Safety | 9–10 | ARC is the default memory model. `owned` keyword enables opt-in ownership/borrow checking. Move semantics validated on typed AST. |
| **S4** | LLVM Backend (Optional) | 11–12 | Feature-gated behind `llvm` flag. Replaces C emitter with direct LLVM IR generation. Enables `--emit-llvm`, JIT, and native binary output. |

### Memory Model: Three-Tier (Opt-In Ownership)

Snap uses a three-tier memory model where safety increases left-to-right but control decreases:

1. **GC / ARC (default, no annotation needed)** — Automatic Reference Counting. The compiler inserts retain/release. No user effort required. This is the default for all variables.
2. **Ownership (opt-in with `owned` keyword)** — Per-variable opt-in. When a variable is declared `owned`, it follows Rust-like ownership rules: exactly one owner, moves on assignment, borrows via reference. The borrow checker validates these rules in S3.
3. **Unsafe Manual (inside `unsafe` blocks)** — Raw pointer access, no ARC, no borrow checking. For FFI and performance-critical hot paths.

## Technology Stack

| Component | Choice | Rationale |
|---|---|---|
| **Compiler Host Language** | Rust 2021 edition | Zero-cost abstractions; memory safety; optional `owned` keyword alignment; `cc` crate for C compilation |
| **C Backend (default)** | `cc` 1.0 + system C compiler (clang/gcc) | Emit C code and compile with system compiler; zero LLVM dependency; enables fast bootstrap |
| **LLVM Backend (optional)** | LLVM 18 via `inkwell` 0.9 (feature-gated) | Mature optimization pipeline (O3, SROA, inlining); broad target support; enabled with `--features llvm` |
| **Lexer** | Hand-written (no generator) | Full control over indentation-aware tokenization; no external dependency overhead |
| **Parser** | Recursive descent (hand-written) | Simplest to debug; idiomatic for expression-oriented languages; easy error recovery |
| **Build System** | `cargo` with workspace | Standard Rust tooling; incremental compilation; testing built-in |
| **Testing** | `cargo test` + integration tests | `#[test]` for lexer/parser unit tests; `.snap` source files for end-to-end compilation tests |
| **Stages** | S1–S4 incremental | S1: C-transpiler (chunks 1–6); S2: Type inference (chunks 7–8); S3: Ownership (chunks 9–10); S4: LLVM backend, optional (chunks 11–12) |
| **REPL / JIT** | (deferred, S4) | Available in S4 when LLVM backend is enabled; S1–S3 use compile-and-run via C compilation |

## Project Directory Structure

```
snap-compiler/
├── Cargo.toml
├── src/
│   ├── main.rs                  # CLI entry point: read .snap file, orchestrate pipeline
│   ├── lib.rs                   # Library root; re-exports public API
│   ├── lexer/
│   │   ├── mod.rs               # Lexer public interface
│   │   ├── cursor.rs            # Char-by-char source iterator (tracks line/col)
│   │   └── token.rs             # Token enum + Span struct
│   ├── parser/
│   │   ├── mod.rs               # Parser public interface
│   │   ├── ast.rs               # AST node definitions (all types in one place)
│   │   ├── expr.rs              # Expression parser (binary, unary, primary)
│   │   └── stmt.rs              # Statement parser (function, if, while, assignment)
│   ├── semantic/
│   │   ├── mod.rs               # Semantic analysis public interface
│   │   ├── types.rs             # SnapType enum, TypeScheme, type constructors
│   │   ├── symbol_table.rs      # Scoped symbol table with ownership tracking
│   │   └── infer.rs             # Hindley-Milner type inference (constraints + unification)
│   ├── cg_emit/
│   │   ├── mod.rs               # C emitter public interface
│   │   ├── expr.rs              # Expression → C translation
│   │   └── stmt.rs              # Statement → C translation
│   ├── borrowck/
│   │   ├── mod.rs               # Borrow checker public interface
│   │   └── checker.rs           # Move/borrow validation pass over typed AST
│   └── codegen/
│       ├── mod.rs               # Codegen public interface (LLVM, optional)
│       ├── context.rs           # LLVMContext wrapper (module, builder, execution engine)
│       └── lower.rs             # AST -> LLVM IR lowering (recursive traversal)
└── tests/
    ├── lexer_tests.rs           # Unit tests for tokenization
    ├── parser_tests.rs          # Unit tests for parsing
    ├── semantic_tests.rs        # Unit tests for type inference
    ├── cg_emit_tests.rs         # Unit tests for C emitter
    └── integration/             # Full .snap files compiled and run
        ├── hello.snap
        ├── fib.snap
        ├── extern_test.snap
        └── ownership.snap
```

## Cargo.toml (final form, added incrementally)

```toml
[package]
name = "snap-compiler"
version = "0.1.0"
edition = "2021"

[dependencies]
cc = "1.0"           # C compilation backend (S1, always enabled)
anyhow = "1.0"       # Flexible error handling
thiserror = "2.0"    # Derive macro for error types
clap = { version = "4", features = ["derive"] }  # CLI argument parsing

[features]
default = []
llvm = ["dep:inkwell"]          # Enable LLVM backend (S4)
llvm18 = ["inkwell/llvm18-0"]

[dependencies.inkwell]
version = "0.9"
optional = true
default-features = false
```

---

## Chunk 1: Project Scaffold, Module Structure, and CLI Entry Point

**Goal:** A compilable Rust project that accepts a `.snap` file path, prints it, and exits. Establishes the full module tree (all modules stubbed out) so that every subsequent chunk can add real code to pre-existing files.

### Files to Create

**`Cargo.toml`** — as shown above.

**`src/main.rs`**:
```rust
use clap::Parser;
use std::path::PathBuf;

#[derive(Parser)]
#[command(name = "snapc", about = "Snap language compiler")]
struct Cli {
    /// Input .snap file
    file: PathBuf,
    /// Emit C code (S1 default)
    #[arg(long)]
    emit_c: bool,
    /// Emit LLVM IR instead of compiling to binary (S4, requires `llvm` feature)
    #[arg(long)]
    emit_llvm: bool,
    /// Run with JIT (REPL mode, S4, requires `llvm` feature)
    #[arg(long)]
    jit: bool,
    /// Output binary path
    #[arg(short, long)]
    output: Option<PathBuf>,
}

fn main() -> anyhow::Result<()> {
    let cli = Cli::parse();
    let source = std::fs::read_to_string(&cli.file)?;
    println!("Compiling: {}", cli.file.display());
    println!("Source:\n{}", source);
    Ok(())
}
```

**`src/lib.rs`**:
```rust
pub mod lexer;
pub mod parser;
pub mod cg_emit;
pub mod semantic;
pub mod borrowck;
#[cfg(feature = "llvm")]
pub mod codegen;
```

**`src/lexer/mod.rs`**, **`src/lexer/token.rs`**, **`src/lexer/cursor.rs`** — all with empty public stubs (e.g. `pub struct Lexer;`).

**`src/parser/mod.rs`**, **`src/parser/ast.rs`**, **`src/parser/expr.rs`**, **`src/parser/stmt.rs`** — all with empty public stubs.

**`src/semantic/mod.rs`**, **`src/semantic/types.rs`**, **`src/semantic/symbol_table.rs`**, **`src/semantic/infer.rs`** — all stubs.

**`src/borrowck/mod.rs`**, **`src/borrowck/checker.rs`** — all stubs.

**`src/codegen/mod.rs`**, **`src/codegen/context.rs`**, **`src/codegen/lower.rs`** — all stubs.

### Testing / Verification
```bash
cargo check
cargo run -- test.snap   # (test.snap can be an empty file)
```

### Milestone
**M1: "It Compiles!"** — The compiler project builds, accepts CLI arguments, and reads source files. You have a clear module structure ready for incremental filling.

### Depends On
Nothing.

---

## Chunk 2: Cursor (Source Iterator) and Token Definitions

**Goal:** Implement the `Cursor` (character-by-character iterator with line/column tracking) and define the `Token` enum for all Snap language tokens. No lexing logic yet — just the data structures.

### Chunk 2-A: `src/lexer/token.rs`

```rust
use std::fmt;

#[derive(Debug, Clone, PartialEq)]
pub struct Span {
    pub start: usize,   // byte offset from start of source
    pub end: usize,
    pub line: usize,    // 1-indexed
    pub column: usize,  // 1-indexed
}

#[derive(Debug, Clone, PartialEq)]
pub struct Spanned<T> {
    pub item: T,
    pub span: Span,
}

#[derive(Debug, Clone, PartialEq)]
pub enum TokenKind {
    // Literals
    Int(String),
    Float(String),
    Str(String),
    Bool(String), // "True" | "False"

    // Identifiers & Keywords
    Ident(String),
    Def,
    If,
    Elif,
    Else,
    While,
    Return,
    Unsafe,
    And,
    Or,
    Not,
    None,
    Pass,
    Dynamic,   // `dynamic` escape-hatch type
    Extern,    // `extern` block declaration
    Owned,     // `owned` opt-in ownership keyword

    // Delimiters
    LParen,   // (
    RParen,   // )
    LBracket, // [
    RBracket, // ]
    Colon,    // :
    Comma,    // ,
    Arrow,    // ->

    // Operators
    Plus,       // +
    Minus,      // -
    Star,       // *
    Slash,      // /
    DoubleSlash, // //
    Percent,    // %
    Eq,         // ==
    Neq,        // !=
    Lt,         // <
    Gt,         // >
    Le,         // <=
    Ge,         // >=
    Assign,     // =

    // Indentation
    Indent,
    Dedent,
    Newline,

    // Special
    EOF,
    Error(String),
}
```

### Chunk 2-B: `src/lexer/cursor.rs`

```rust
pub struct Cursor {
    chars: Vec<char>,
    pos: usize,
    line: usize,
    col: usize,
}

impl Cursor {
    pub fn new(source: &str) -> Self { /* ... */ }
    pub fn peek(&self) -> Option<char> { self.chars.get(self.pos).copied() }
    pub fn peek_next(&self) -> Option<char> { self.chars.get(self.pos + 1).copied() }
    pub fn bump(&mut self) -> Option<char> { /* advance and return current */ }
    pub fn is_eof(&self) -> bool { self.pos >= self.chars.len() }
    pub fn line(&self) -> usize { self.line }
    pub fn col(&self) -> usize { self.col }
    pub fn pos(&self) -> usize { self.pos }
}
```

### Testing
```rust
#[test]
fn test_cursor_basic() {
    let mut c = Cursor::new("ab");
    assert_eq!(c.bump(), Some('a'));
    assert_eq!(c.bump(), Some('b'));
    assert_eq!(c.bump(), None);
}

#[test]
fn test_token_kind_debug() {
    let t = TokenKind::Def;
    assert_eq!(format!("{:?}", t), "Def");
}
```

### Depends On
Chunk 1 (project scaffold).

### Milestone
**M2: "Tokens Defined"** — All token types are modeled; cursor can walk source characters.

---

## Chunk 3: Lexer and Parser

**Goal:** A complete Lexer that converts Snap source code into a `Vec<Spanned<TokenKind>>` with proper `Indent`/`Dedent` token insertion (the classic Python algorithm: count spaces relative to indent stack). Then build a recursive-descent Parser that converts the token stream into a typed AST (`Program` with `Stmt` and `Expr` nodes).

### `src/lexer/mod.rs`

```rust
mod cursor;
mod token;
pub use cursor::*;
pub use token::*;

pub struct Lexer {
    cursor: Cursor,
    indent_stack: Vec<usize>,  // tracks column positions of indent levels
    tokens: Vec<Spanned<TokenKind>>,
    pending: Vec<Spanned<TokenKind>>, // buffer for Indent/Dedent
    eof_emitted: bool,
}

impl Lexer {
    pub fn new(source: &str) -> Self { /* ... */ }

    /// Tokenize the entire source
    pub fn tokenize(&mut self) -> Result<Vec<Spanned<TokenKind>>, LexError> {
        while !self.cursor.is_eof() {
            self.consume_token()?;
        }
        // Emit pending dedents and EOF
        self.drain_indent_stack();
        self.tokens.push(Spanned::eof(self.cursor.pos()));
        Ok(std::mem::take(&mut self.tokens))
    }

    fn consume_token(&mut self) -> Result<(), LexError> {
        self.skip_whitespace();  // does NOT skip newlines
        if self.cursor.is_eof() { return Ok(()); }

        let c = self.cursor.peek().unwrap();
        match c {
            '\n' => self.handle_newline()?,
            '#' => self.skip_comment(),
            '"' | '\'' => self.read_string()?,
            c if c.is_ascii_digit() => self.read_number(),
            c if is_ident_start(c) => self.read_identifier_or_keyword(),
            _ => self.read_operator_or_delimiter(),
        }
        Ok(())
    }

    fn handle_newline(&mut self) -> Result<(), LexError> {
        // 1. Record newline token
        // 2. Peek at the next line's indentation
        // 3. Compare to indent_stack to emit Indent or Dedent(s)
    }

    fn read_number(&mut self) { /* handle int and float */ }
    fn read_string(&mut self) -> Result<(), LexError> { /* handle "..." and '...' */ }
    fn read_identifier_or_keyword(&mut self) { /* match keywords vs idents */ }
    fn read_operator_or_delimiter(&mut self) { /* multi-char ops: ==, !=, <=, >=, //, -> */ }
}
```

**`LexError` type**:
```rust
#[derive(Debug, Clone)]
pub struct LexError {
    pub message: String,
    pub span: Span,
}
```

### Indentation Algorithm (critical detail)
```
On newline:
  - Emit Newline token
  - Skip whitespace on next line, count leading spaces -> indent_level
  - If indent_level > indent_stack.top(): push, emit Indent
  - If indent_level < indent_stack.top(): pop until match, emit Dedent for each pop
  - If indent_level == indent_stack.top(): nothing
  - Empty lines / comment-only lines: do NOT affect indent stack
```

### Testing
```rust
#[test]
fn test_lex_simple_expr() {
    let mut lex = Lexer::new("x = 1 + 2\n");
    let tokens = lex.tokenize().unwrap();
    let kinds: Vec<_> = tokens.iter().map(|t| &t.item).collect();
    assert_eq!(kinds, vec![
        &TokenKind::Ident("x".into()),
        &TokenKind::Assign,
        &TokenKind::Int("1".into()),
        &TokenKind::Plus,
        &TokenKind::Int("2".into()),
        &TokenKind::Newline,
        &TokenKind::EOF,
    ]);
}

#[test]
fn test_lex_indentation() {
    let src = "def foo():\n    x = 1\n    y = 2\n";
    let tokens = Lexer::new(src).tokenize().unwrap();
    // Expect: Def, Ident("foo"), LParen, RParen, Colon, Newline,
    //         Indent, Ident("x"), Assign, Int("1"), Newline,
    //         Ident("y"), Assign, Int("2"), Newline,
    //         Dedent, EOF
}

#[test]
fn test_lex_string() { /* "hello" -> Str("hello") */ }
#[test]
fn test_lex_operators() { /* ==, !=, <=, >=, //, -> */ }
```

### Parser (`src/parser/`)

The parser is a recursive-descent, hand-written parser split into expression parsing and statement parsing.

#### `src/parser/expr.rs` — Expression Parser

```rust
use crate::lexer::{TokenKind, Spanned};
use crate::parser::ast::*;

pub struct ExprParser<'a> {
    tokens: &'a [Spanned<TokenKind>],
    pos: usize,
}

impl<'a> ExprParser<'a> {
    pub fn new(tokens: &'a [Spanned<TokenKind>]) -> Self { /* ... */ }

    pub fn parse_expression(&mut self) -> Result<Expr, ParseError> {
        self.parse_logical_or()
    }

    fn parse_logical_or(&mut self) -> Result<Expr, ParseError> {
        let mut left = self.parse_logical_and()?;
        while self.check(&TokenKind::Or) {
            self.advance();
            let right = self.parse_logical_and()?;
            left = Expr::BinaryOp {
                left: Box::new(left), op: BinaryOpKind::Or, right: Box::new(right),
            };
        }
        Ok(left)
    }
    // ... parse_logical_and, parse_comparison, parse_term, parse_factor, parse_unary, parse_primary
}
```

#### `src/parser/stmt.rs` — Statement Parser

```rust
use crate::lexer::{TokenKind, Spanned};
use crate::parser::ast::*;

pub struct StmtParser<'a> { /* tokens, pos */ }

impl<'a> StmtParser<'a> {
    pub fn parse_statement(&mut self) -> Result<Stmt, ParseError> {
        match self.peek() {
            TokenKind::Def => self.parse_function_def(),
            TokenKind::If => self.parse_if(),
            TokenKind::While => self.parse_while(),
            TokenKind::Return => self.parse_return(),
            TokenKind::Pass => { self.advance(); Ok(Stmt::Pass) }
            TokenKind::Extern => self.parse_extern_block(),
            TokenKind::Ident(_) => self.parse_assignment_or_expr(),
            _ => Err(ParseError { message: "unexpected token".into(), span: todo!() }),
        }
    }
}
```

#### `src/parser/mod.rs` — Program Parser

```rust
mod ast;
mod expr;
mod stmt;
pub use ast::*;
pub use expr::*;
pub use stmt::*;

use crate::lexer::{Spanned, TokenKind, Lexer};

pub struct Parser {
    tokens: Vec<Spanned<TokenKind>>,
    pos: usize,
}

impl Parser {
    pub fn new(source: &str) -> Result<Self, ParseError> {
        let mut lex = Lexer::new(source);
        let tokens = lex.tokenize()?;
        Ok(Parser { tokens, pos: 0 })
    }

    pub fn parse_program(&mut self) -> Result<Program, ParseError> {
        let mut stmts = Vec::new();
        while !self.is_at_end() {
            stmts.push(self.parse_statement()?);
        }
        Ok(Program { stmts })
    }
}
```

### Testing (Parser)

```rust
#[test]
fn test_parse_function_def() {
    let src = "def add(x: int, y: int) -> int:\n    return x + y\n";
    let mut p = Parser::new(src).unwrap();
    let prog = p.parse_program().unwrap();
    assert_eq!(prog.stmts.len(), 1);
    match &prog.stmts[0] {
        Stmt::FunctionDef { name, .. } => assert_eq!(name, "add"),
        _ => panic!("expected FunctionDef"),
    }
}
```

### Depends On
Chunk 2 (Token, Cursor).

### Milestone
**M3: "Lexer + Parser Complete"** — Lexer produces tokens with correct indentation handling. Parser converts tokens into a typed AST. `cargo test` passes lexer and parser unit tests.

---

## Chunk 4: C Emitter — Expression to C

**Goal:** Build the C emitter for expressions. This chunk defines the C emitter module structure and implements translation of Snap AST expressions into C code strings. AST node types (from chunk 3) are the input; the emitter produces `String` buffers of C source.

### `src/cg_emit/mod.rs`

```rust
mod expr;
mod stmt;
pub use expr::*;
pub use stmt::*;

use crate::parser::ast::*;

/// Emit C source code for a full program.
/// Returns a String containing valid C code.
pub fn emit_program(program: &Program) -> Result<String, EmitError> {
    let mut emitter = CEmitter::new();
    emitter.emit_program(program)?;
    Ok(emitter.buf)
}

pub struct CEmitter {
    buf: String,
    indent: usize,
}

impl CEmitter {
    pub fn new() -> Self {
        CEmitter {
            buf: String::new(),
            indent: 0,
        }
    }

    fn w(&mut self, s: &str) {
        self.buf.push_str(s);
    }

    fn wl(&mut self, s: &str) {
        self.buf.push_str(s);
        self.buf.push('\n');
    }

    fn indent_str(&self) -> String {
        "    ".repeat(self.indent)
    }

    fn push_indent(&mut self) {
        self.buf.push_str(&self.indent_str());
    }
}
```

### `src/cg_emit/expr.rs`

```rust
use crate::parser::ast::*;
use super::CEmitter;

impl CEmitter {
    /// Emit a Snap expression as a C expression string.
    /// Returns the emitted text (inline, no trailing newline).
    pub fn emit_expr(&mut self, expr: &Expr) -> Result<String, EmitError> {
        match expr {
            Expr::Literal(lit) => self.emit_literal(lit),
            Expr::Ident(name) => Ok(name.clone()),
            Expr::BinaryOp { left, op, right } => self.emit_binary_op(left, *op, right),
            Expr::UnaryOp { op, expr } => self.emit_unary_op(*op, expr),
            Expr::Call { function, args } => self.emit_call(function, args),
            Expr::Group(inner) => {
                let inner_str = self.emit_expr(inner)?;
                Ok(format!("({})", inner_str))
            }
        }
    }

    fn emit_literal(&mut self, lit: &Literal) -> Result<String, EmitError> {
        match lit {
            Literal::Int(val) => Ok(format!("{}", val)),
            Literal::Float(val) => Ok(format!("{}", val)),
            Literal::Bool(true) => Ok("1".to_string()),
            Literal::Bool(false) => Ok("0".to_string()),
            Literal::Str(val) => Ok(format!("\"{}\"", val.escape_default())),
            Literal::None => Ok("0".to_string()),
        }
    }

    fn emit_binary_op(&mut self, left: &Expr, op: BinaryOpKind, right: &Expr) -> Result<String, EmitError> {
        let lhs = self.emit_expr(left)?;
        let rhs = self.emit_expr(right)?;
        let c_op = match op {
            BinaryOpKind::Add => "+",
            BinaryOpKind::Sub => "-",
            BinaryOpKind::Mul => "*",
            BinaryOpKind::Div => "/",
            BinaryOpKind::FloorDiv => "/", // C truncates toward zero; note for negative
            BinaryOpKind::Mod => "%",
            BinaryOpKind::Eq => "==",
            BinaryOpKind::Neq => "!=",
            BinaryOpKind::Lt => "<",
            BinaryOpKind::Gt => ">",
            BinaryOpKind::Le => "<=",
            BinaryOpKind::Ge => ">=",
            BinaryOpKind::And => "&&",
            BinaryOpKind::Or => "||",
        };
        Ok(format!("({} {} {})", lhs, c_op, rhs))
    }

    fn emit_unary_op(&mut self, op: UnaryOpKind, expr: &Expr) -> Result<String, EmitError> {
        let inner = self.emit_expr(expr)?;
        match op {
            UnaryOpKind::Neg => Ok(format!("(-{})", inner)),
            UnaryOpKind::Not => Ok(format!("(!{})", inner)),
        }
    }

    fn emit_call(&mut self, function: &str, args: &[Expr]) -> Result<String, EmitError> {
        let args_str: Result<Vec<String>, _> = args.iter().map(|a| self.emit_expr(a)).collect();
        Ok(format!("{}({})", function, args_str?.join(", ")))
    }
}

#[derive(Debug, Clone)]
pub struct EmitError {
    pub message: String,
}
```

### Testing

```rust
#[test]
fn test_emit_int_literal() {
    let mut e = CEmitter::new();
    let expr = Expr::Literal(Literal::Int(42));
    assert_eq!(e.emit_expr(&expr).unwrap(), "42");
}

#[test]
fn test_emit_binary_add() {
    let mut e = CEmitter::new();
    let expr = Expr::BinaryOp {
        left: Box::new(Expr::Literal(Literal::Int(1))),
        op: BinaryOpKind::Add,
        right: Box::new(Expr::Literal(Literal::Int(2))),
    };
    assert_eq!(e.emit_expr(&expr).unwrap(), "(1 + 2)");
}

#[test]
fn test_emit_call() {
    let mut e = CEmitter::new();
    let expr = Expr::Call {
        function: "print_int".into(),
        args: vec![Expr::Literal(Literal::Int(99))],
    };
    assert_eq!(e.emit_expr(&expr).unwrap(), "print_int(99)");
}
```

### Depends On
Chunk 3 (lexer, parser, AST types). The parser must be functional so we can test end-to-end: snap source → AST → C output.

### Milestone
**M4: "C Emitter — Expressions"** — The C emitter can translate any Snap expression into a C expression string. Run `cargo test` to verify emitter correctness.

---

## Chunk 5: C Emitter — Statements and Variable Declarations

**Goal:** Extend the C emitter to translate Snap statements (assignment, variable declarations, extern blocks, return, pass) into C code. Each statement is emitted as one or more lines of C source.

### `src/cg_emit/stmt.rs`

```rust
use crate::parser::ast::*;
use crate::cg_emit::CEmitter;

impl CEmitter {
    /// Emit a single statement, appending C source lines to `self.buf`.
    pub fn emit_stmt(&mut self, stmt: &Stmt) -> Result<(), EmitError> {
        match stmt {
            Stmt::Assignment { target, value, explicit_type, is_owned } => {
                self.emit_assignment(target, value, explicit_type.as_ref(), *is_owned)
            }
            Stmt::Expr { expr } => {
                let c_expr = self.emit_expr(expr)?;
                self.push_indent();
                self.wl(&format!("{};", c_expr));
                Ok(())
            }
            Stmt::Return { value } => {
                self.push_indent();
                match value {
                    Some(expr) => {
                        let c_expr = self.emit_expr(expr)?;
                        self.wl(&format!("return {};", c_expr));
                    }
                    None => self.wl("return;"),
                }
                Ok(())
            }
            Stmt::Pass => Ok(()),
            _ => Err(EmitError { message: format!("statement type not yet supported in C emitter") }),
        }
    }

    fn emit_assignment(
        &mut self,
        target: &Pattern,
        value: &Expr,
        explicit_type: Option<&Type>,
        is_owned: bool,
    ) -> Result<(), EmitError> {
        let name = match target {
            Pattern::Ident(n) => n.clone(),
        };
        let c_val = self.emit_expr(value)?;
        self.push_indent();

        // Determine C type: use explicit type annotation or default to int64_t
        let c_type = match explicit_type {
            Some(ty) => self.snap_type_to_c(ty),
            None => "int64_t".to_string(),
        };

        // `owned` keyword translates to no change in C (ownership is a Rust/Snap-level concept)
        self.wl(&format!("{} {} = {};", c_type, name, c_val));
        Ok(())
    }

    /// Map a Snap Type to a C type string.
    pub fn snap_type_to_c(&self, ty: &Type) -> String {
        match ty {
            Type::Int => "int64_t",
            Type::Float => "double",
            Type::Bool => "uint8_t",
            Type::Str => "char*",
            Type::Void => "void",
            Type::Dynamic => "void*",       // dynamic escapes to void pointer
            Type::Optional(inner) => return format!("{}*", self.snap_type_to_c(inner)),
            Type::Named(name) => return name.clone(),
            _ => "int64_t", // fallback
        }.to_string()
    }
}
```

### Testing

```rust
#[test]
fn test_emit_assignment_int() {
    let mut e = CEmitter::new();
    let stmt = Stmt::Assignment {
        target: Pattern::Ident("x".into()),
        value: Expr::Literal(Literal::Int(42)),
        explicit_type: None,
        is_owned: false,
    };
    e.emit_stmt(&stmt).unwrap();
    assert!(e.buf.contains("int64_t x = 42;"));
}

#[test]
fn test_emit_return_expr() {
    let mut e = CEmitter::new();
    let stmt = Stmt::Return {
        value: Some(Expr::Ident("x".into())),
    };
    e.emit_stmt(&stmt).unwrap();
    assert!(e.buf.contains("return x;"));
}

#[test]
fn test_emit_expr_stmt() {
    let mut e = CEmitter::new();
    let stmt = Stmt::Expr {
        expr: Expr::Call {
            function: "print_int".into(),
            args: vec![Expr::Literal(Literal::Int(7))],
        },
    };
    e.emit_stmt(&stmt).unwrap();
    assert!(e.buf.contains("print_int(7);"));
}
```

### Depends On
Chunk 4 (C emitter expression module, AST types).

### Milestone
**M5: "C Emitter — Statements"** — The C emitter can translate assignments, returns, and expression statements into valid C. Run `cargo test` to verify.

---

## Chunk 6: C Emitter — Program, Functions, Extern Blocks, and `--emit-c` Integration

**Goal:** Complete the C emitter with function definitions, control flow (if/while), `extern` block support, and the top-level `__snap_main` entry point. Wire `--emit-c` into the CLI so `snapc --emit-c file.snap` produces a compilable `.c` file.

### `src/cg_emit/stmt.rs` (continued)

```rust
use crate::parser::ast::*;
use crate::cg_emit::CEmitter;
use crate::cg_emit::expr::*;

impl CEmitter {
    /// Emit a full function definition as C code.
    pub fn emit_function(&mut self, name: &str, params: &[Param], ret: &Option<Type>, body: &Block) -> Result<(), EmitError> {
        let ret_c = ret.as_ref().map(|t| self.snap_type_to_c(t)).unwrap_or("int64_t".to_string());
        let params_c: Vec<String> = params.iter()
            .map(|p| format!("{} {}", self.snap_type_to_c(p.type_hint.as_ref().unwrap_or(&Type::Int)), p.name))
            .collect();
        self.wl(&format!("{} {}({}) {{", ret_c, name, params_c.join(", ")));
        self.indent += 1;
        for stmt in &body.stmts {
            self.emit_stmt(stmt)?;
        }
        self.indent -= 1;
        self.wl("}");
        Ok(())
    }

    /// Emit an `extern` block as a C function declaration.
    pub fn emit_extern(&mut self, name: &str, params: &[Param], ret: &Option<Type>) -> Result<(), EmitError> {
        let ret_c = ret.as_ref().map(|t| self.snap_type_to_c(t)).unwrap_or("int64_t".to_string());
        let params_c: Vec<String> = params.iter()
            .map(|p| format!("{} {}", self.snap_type_to_c(p.type_hint.as_ref().unwrap_or(&Type::Int)), p.name))
            .collect();
        self.wl(&format!("{} {}({});", ret_c, name, params_c.join(", ")));
        Ok(())
    }

    /// Emit `if` / `elif` / `else` as C if-else.
    pub fn emit_if(&mut self, cond: &Expr, then_block: &Block, elifs: &[(Expr, Block)], else_block: &Option<Block>) -> Result<(), EmitError> {
        let c_cond = self.emit_expr(cond)?;
        self.push_indent();
        self.wl(&format!("if ({}) {{", c_cond));
        self.indent += 1;
        for stmt in &then_block.stmts { self.emit_stmt(stmt)?; }
        self.indent -= 1;
        self.push_indent();
        self.wl("}");
        for (econd, eblock) in elifs {
            let c_econd = self.emit_expr(econd)?;
            self.push_indent();
            self.wl(&format!(" else if ({}) {{", c_econd));
            self.indent += 1;
            for stmt in &eblock.stmts { self.emit_stmt(stmt)?; }
            self.indent -= 1;
            self.push_indent();
            self.wl("}");
        }
        if let Some(eb) = else_block {
            self.push_indent();
            self.wl("else {");
            self.indent += 1;
            for stmt in &eb.stmts { self.emit_stmt(stmt)?; }
            self.indent -= 1;
            self.push_indent();
            self.wl("}");
        }
        Ok(())
    }

    /// Emit `while` as C while.
    pub fn emit_while(&mut self, cond: &Expr, body: &Block) -> Result<(), EmitError> {
        let c_cond = self.emit_expr(cond)?;
        self.push_indent();
        self.wl(&format!("while ({}) {{", c_cond));
        self.indent += 1;
        for stmt in &body.stmts { self.emit_stmt(stmt)?; }
        self.indent -= 1;
        self.push_indent();
        self.wl("}");
        Ok(())
    }
}
```

### `src/cg_emit/mod.rs` — `emit_program` complete

```rust
impl CEmitter {
    /// Emit the full program as a C file.
    /// Wraps everything in a __snap_main entry point.
    pub fn emit_program(&mut self, program: &Program) -> Result<(), EmitError> {
        // Emit #includes
        self.wl("#include <stdint.h>");
        self.wl("#include <stdio.h>");
        self.wl("");

        // First pass: emit extern blocks as forward declarations
        for stmt in &program.stmts {
            if let Stmt::ExternBlock { name, params, return_type, .. } = stmt {
                self.emit_extern(name, params, return_type)?;
            }
        }

        // Second pass: emit function definitions
        for stmt in &program.stmts {
            match stmt {
                Stmt::FunctionDef { name, params, return_type, body } => {
                    self.emit_function(name, params, return_type, body)?;
                }
                Stmt::ExternBlock { .. } => {} // already handled
                _ => self.emit_stmt(stmt)?,
            }
        }
        Ok(())
    }
}
```

### `src/main.rs` — `--emit-c` integration

```rust
fn main() -> anyhow::Result<()> {
    let cli = Cli::parse();
    let source = std::fs::read_to_string(&cli.file)?;

    // Parse
    let mut parser = snap_compiler::parser::Parser::new(&source)?;
    let program = parser.parse_program()?;

    // Emit C (S1 default)
    if cli.emit_c || (!cli.emit_llvm && !cli.jit) {
        let c_code = snap_compiler::cg_emit::emit_program(&program)?;
        if let Some(path) = &cli.output {
            let c_path = path.with_extension("c");
            std::fs::write(&c_path, &c_code)?;
            // Compile with cc
            cc::Build::new()
                .file(&c_path)
                .compile("snap_program");
            println!("Compiled {} -> {:?}", cli.file.display(), path);
        } else {
            println!("{}", c_code);
        }
        return Ok(());
    }

    // Future: S2-S4 pipelines
    println!("Compiling: {}", cli.file.display());
    Ok(())
}
```

### Testing

```rust
#[test]
fn test_emit_function_def() {
    let mut e = CEmitter::new();
    let body = Block { stmts: vec![
        Stmt::Return { value: Some(Expr::Literal(Literal::Int(0))) }
    ], span: todo!() };
    e.emit_function("add", &[], &Some(Type::Int), &body).unwrap();
    assert!(e.buf.contains("int64_t add()"));
    assert!(e.buf.contains("return 0;"));
}

#[test]
fn test_emit_extern_block() {
    let mut e = CEmitter::new();
    e.emit_extern("printf", &[
        Param { name: "fmt".into(), type_hint: Some(Type::Str) },
    ], &Some(Type::Int)).unwrap();
    assert!(e.buf.contains("int64_t printf(char* fmt);"));
}

#[test]
fn test_emit_program_includes() {
    let prog = Program { stmts: vec![] };
    let mut e = CEmitter::new();
    e.emit_program(&prog).unwrap();
    assert!(e.buf.contains("#include <stdint.h>"));
}
```

### Depends On
Chunks 4–5 (C emitter expr + stmt modules).

### Milestone
**M6: "C Emitter — Full Program"** — The C emitter produces complete C source files with functions, extern declarations, control flow, and proper `#include` headers. `snapc --emit-c file.snap` generates compilable `.c` output.

---

## Chunk 7: Symbol Table and Type Definitions

**Goal:** Build the symbol table infrastructure and the `SnapType` representation used by the semantic analyzer. This is a data + logic chunk that the type inference pass will use.

### `src/semantic/types.rs`

```rust
use std::collections::HashMap;

/// The internal representation of types during inference
#[derive(Debug, Clone, PartialEq)]
pub enum SnapType {
    Prim(PrimType),
    Dynamic,                             // escape hatch: disables static type checking
    List(Box<SnapType>),
    Optional(Box<SnapType>),
    Result(Box<SnapType>, Box<SnapType>),
    Func(Vec<SnapType>, Box<SnapType>),
    Named(String),
    /// A type variable (for Hindley-Milner inference)
    Var(TypeVar),
    /// A type variable that has been resolved to a concrete type
    Solved(Box<SnapType>),
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct TypeVar(pub usize);

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum PrimType {
    Int,
    Float,
    Bool,
    Str,
    Void,
}
```

### `src/semantic/symbol_table.rs`

```rust
use std::collections::HashMap;
use crate::semantic::types::SnapType;

/// Ownership state of a variable
#[derive(Debug, Clone, PartialEq)]
pub enum OwnershipState {
    Owned,
    Borrowed,
    Moved,
}

/// Symbol metadata stored in the table
#[derive(Debug, Clone)]
pub struct Symbol {
    pub ty: SnapType,
    pub ownership: OwnershipState,
    pub depth: usize,
}

/// Scoped symbol table with stack-based scope management
pub struct SymbolTable {
    scopes: Vec<HashMap<String, Symbol>>,
    current_depth: usize,
}

impl SymbolTable {
    pub fn new() -> Self { /* ... */ }

    /// Enter a new scope (e.g. on block entry)
    pub fn enter_scope(&mut self) { /* ... */ }

    /// Exit the current scope, discarding its symbols
    pub fn exit_scope(&mut self) { /* ... */ }

    /// Insert a symbol into the current scope
    pub fn insert(&mut self, name: &str, ty: SnapType, ownership: OwnershipState) { /* ... */ }

    /// Look up a symbol by name (searches from innermost scope outward)
    pub fn lookup(&self, name: &str) -> Option<&Symbol> { /* ... */ }

    /// Check if a symbol exists in the current scope only
    pub fn exists_in_current_scope(&self, name: &str) -> bool { /* ... */ }

    /// Mark a symbol as moved
    pub fn mark_moved(&mut self, name: &str) { /* ... */ }
}
```

### Testing
```rust
#[test]
fn test_symbol_table_scope_basic() {
    let mut st = SymbolTable::new();
    st.insert("x", SnapType::Prim(PrimType::Int), OwnershipState::Owned);
    assert!(st.lookup("x").is_some());
    st.enter_scope();
    st.insert("y", SnapType::Prim(PrimType::Bool), OwnershipState::Owned);
    assert!(st.lookup("x").is_some()); // outer scope visible
    assert!(st.lookup("y").is_some()); // inner scope visible
    st.exit_scope();
    assert!(st.lookup("y").is_none()); // inner scope gone
    assert!(st.lookup("x").is_some()); // outer still visible
}

#[test]
fn test_type_var_equality() {
    let a = TypeVar(1);
    let b = TypeVar(1);
    let c = TypeVar(2);
    assert_eq!(a, b);
    assert_ne!(a, c);
}
```

### Depends On
Chunk 3 (AST types are defined in the parser module). Symbol table is standalone and can be developed in parallel with chunks 4–6.

### Milestone
**M7: "Symbols Tracked"** — The symbol table correctly models scope nesting, variable lookups, and the `Dynamic` type. Ownership tracking is deferred to S3 (chunks 9–10); the symbol table records type but does not enforce ownership in this stage.

---

## Chunk 8: Type Inference Engine (Hindley-Milner)

**Goal:** Implement a constraint-based type inference system using Algorithm W (or Algorithm J). Walks the AST, generates type constraints from expressions, and unifies them to resolve all type variables to concrete types. This is the "secret sauce" that makes Snap feel dynamic while being static.

### `src/semantic/infer.rs`

```rust
use std::collections::HashMap;
use crate::parser::ast::*;
use crate::semantic::types::*;
use crate::semantic::symbol_table::*;

/// A type constraint: two types must be equal
#[derive(Debug, Clone)]
pub struct Constraint {
    pub left: SnapType,
    pub right: SnapType,
    pub span: Option<Span>,  // for error reporting
}

pub struct TypeInferrer {
    type_var_counter: usize,
    constraints: Vec<Constraint>,
    substitutions: HashMap<TypeVar, SnapType>,
    pub symbols: SymbolTable,
}

impl TypeInferrer {
    pub fn new() -> Self { /* ... */ }

    /// Run inference on the entire program
    pub fn infer_program(&mut self, program: &Program) -> Result<(), TypeError> {
        // 1. Walk all top-level statements
        for stmt in &program.stmts {
            self.infer_stmt(stmt)?;
        }
        // 2. Resolve all constraints via unification
        self.unify_all()
    }

    fn infer_stmt(&mut self, stmt: &Stmt) -> Result<SnapType, TypeError> {
        match stmt {
            Stmt::Assignment { target, value, .. } => {
                let val_type = self.infer_expr(value)?;
                // Insert or unify the variable's type
                let var_name = match target {
                    Pattern::Ident(name) => name.clone(),
                };
                self.symbols.insert(&var_name, val_type.clone(), OwnershipState::Owned);
                Ok(SnapType::Prim(PrimType::Void))
            }
            Stmt::Expr { expr } => self.infer_expr(expr),
            Stmt::FunctionDef { name, params, return_type, body } => {
                self.infer_function(name, params, return_type, body)
            }
            Stmt::Return { value } => { /* ... */ }
            Stmt::If { condition, then_block, elifs, else_block } => { /* ... */ }
            Stmt::While { condition, body } => { /* ... */ }
            Stmt::Pass | Stmt::Unsafe { .. } => Ok(SnapType::Prim(PrimType::Void)),
        }
    }

    fn infer_expr(&mut self, expr: &Expr) -> Result<SnapType, TypeError> {
        match expr {
            Expr::Literal(lit) => Ok(match lit {
                Literal::Int(_) => SnapType::Prim(PrimType::Int),
                Literal::Float(_) => SnapType::Prim(PrimType::Float),
                Literal::Bool(_) => SnapType::Prim(PrimType::Bool),
                Literal::Str(_) => SnapType::Prim(PrimType::Str),
                Literal::None => SnapType::Optional(Box::new(SnapType::Var(self.fresh_var()))),
            }),
            Expr::Ident(name) => {
                // Look up the type in the symbol table
                if let Some(sym) = self.symbols.lookup(name) {
                    Ok(sym.ty.clone())
                } else {
                    Err(TypeError::new(format!("undefined variable `{}`", name)))
                }
            }
            Expr::BinaryOp { left, op, right } => {
                let left_ty = self.infer_expr(left)?;
                let right_ty = self.infer_expr(right)?;
                match op {
                    BinaryOpKind::Add | BinaryOpKind::Sub
                    | BinaryOpKind::Mul | BinaryOpKind::Div
                    | BinaryOpKind::FloorDiv | BinaryOpKind::Mod => {
                        self.constrain(left_ty.clone(), SnapType::Prim(PrimType::Int))?;
                        self.constrain(right_ty.clone(), SnapType::Prim(PrimType::Int))?;
                        Ok(SnapType::Prim(PrimType::Int))
                    }
                    BinaryOpKind::Eq | BinaryOpKind::Neq
                    | BinaryOpKind::Lt | BinaryOpKind::Gt
                    | BinaryOpKind::Le | BinaryOpKind::Ge => {
                        self.constrain(left_ty, right_ty)?;
                        Ok(SnapType::Prim(PrimType::Bool))
                    }
                    BinaryOpKind::And | BinaryOpKind::Or => {
                        self.constrain(left_ty, SnapType::Prim(PrimType::Bool))?;
                        self.constrain(right_ty, SnapType::Prim(PrimType::Bool))?;
                        Ok(SnapType::Prim(PrimType::Bool))
                    }
                }
            }
            Expr::UnaryOp { op, expr } => { /* similar to binary */ }
            Expr::Call { function, args } => {
                self.infer_call(function, args)
            }
            Expr::Group(inner) => self.infer_expr(inner),
        }
    }

    fn fresh_var(&mut self) -> TypeVar {
        let v = TypeVar(self.type_var_counter);
        self.type_var_counter += 1;
        v
    }

    fn constrain(&mut self, left: SnapType, right: SnapType) -> Result<(), TypeError> {
        // Dynamic type is an escape hatch: it coerces to/from any type.
        // If either side is Dynamic, the constraint is trivially satisfied.
        if left == SnapType::Dynamic || right == SnapType::Dynamic {
            return Ok(());
        }
        self.constraints.push(Constraint { left, right, span: None });
        Ok(())
    }

    fn unify_all(&mut self) -> Result<(), TypeError> {
        // Process each constraint and build substitution map
        // Use the standard unification algorithm:
        // - Occurs check for recursive types
        // - Dynamic unifies with anything (handled in constrain())
        // - Var(v) = T  -> substitute v -> T in all remaining constraints
        // - Prim(a) = Prim(a) -> ok
        // - List(a) = List(b) -> recurse
        // - Func(a1, r1) = Func(a2, r2) -> unify args and return
        Todo
    }

    fn unify(&mut self, left: &SnapType, right: &SnapType) -> Result<(), TypeError> {
        // Apply current substitutions to both sides, then match
    }

    /// Apply accumulated substitutions to a type to get its fully resolved form
    pub fn resolve(&self, ty: &SnapType) -> SnapType { /* ... */ }
}
```

**`TypeError`**:
```rust
#[derive(Debug, Clone)]
pub struct TypeError {
    pub message: String,
    pub span: Option<Span>,
}
```

### `src/semantic/mod.rs`

```rust
mod types;
mod symbol_table;
mod infer;
pub use types::*;
pub use symbol_table::*;
pub use infer::*;

use crate::parser::ast::Program;

/// Run the full semantic analysis pipeline: type inference + symbol resolution
pub fn analyze(program: &Program) -> Result<TypeInferrer, TypeError> {
    let mut inferrer = TypeInferrer::new();
    inferrer.infer_program(program)?;
    Ok(inferrer)
}
```

### Testing
```rust
#[test]
fn test_infer_simple_assignment() {
    let src = "x = 42\n";
    let mut p = Parser::new(src).unwrap();
    let prog = p.parse_program().unwrap();
    let inferrer = analyze(&prog).unwrap();
    let sym = inferrer.symbols.lookup("x").unwrap();
    assert_eq!(sym.ty, SnapType::Prim(PrimType::Int));
}

#[test]
fn test_infer_type_error() {
    let src = "x = 1 + True\n";
    let mut p = Parser::new(src).unwrap();
    let prog = p.parse_program().unwrap();
    assert!(analyze(&prog).is_err());
}

#[test]
fn test_infer_function_return() { /* def f(): return 42 -> Int */ }
#[test]
fn test_infer_call() { /* def f() -> int: ...; x = f() -> int */ }
```

### Depends On
Chunk 7 (symbol table, types).

### Milestone
**M8: "Types Inferred"** — The compiler can infer types for variables, expressions, and functions. Type errors are detected and reported. The `Dynamic` type acts as an escape hatch: variables typed `dynamic` bypass static checking and unify with any type. Codegen still uses the C emitter from S1; LLVM comes in S4.

---

## Chunk 9: Ownership / Borrow Checker — Core Rules (S3)

**Goal:** Implement the core ownership/borrow checking rules. ARC (Automatic Reference Counting) is the default memory model — variables NOT marked `owned` are ARC-managed and skip borrow checking. The `owned` keyword enables per-variable opt-in ownership (move semantics, borrow validation).

### Three-Tier Memory Model Recap

| Tier | Annotation | Behavior | Checked by |
|------|-----------|----------|------------|
| ARC (default) | (none) | Retain/release inserted by compiler; no move semantics | Not checked by borrowck |
| Ownership | `owned` keyword | Exactly one owner; moves on assignment; borrows via `&` ref | `BorrowChecker` in S3 |
| Unsafe Manual | `unsafe` block | Raw pointers; no ARC; no borrow checking | Manual |

### `src/borrowck/checker.rs`

```rust
use crate::parser::ast::*;
use crate::semantic::symbol_table::{SymbolTable, OwnershipState};

/// Validates ownership and borrowing rules for `owned` variables.
/// ARC variables (not marked `owned`) are ignored by this pass.
pub struct BorrowChecker {
    symbols: SymbolTable,
}

impl BorrowChecker {
    pub fn new() -> Self { /* ... */ }

    pub fn check_program(&mut self, program: &Program) -> Result<(), BorrowError> {
        for stmt in &program.stmts {
            self.check_stmt(stmt)?;
        }
        Ok(())
    }

    fn check_stmt(&mut self, stmt: &Stmt) -> Result<(), BorrowError> {
        match stmt {
            Stmt::Assignment { target, value, is_owned, .. } => {
                // Only validate ownership if `is_owned` is true
                if *is_owned {
                    self.check_expr(value)?;
                    let name = match target { Pattern::Ident(n) => n.clone() };
                    self.symbols.insert(&name, todo!(), OwnershipState::Owned);
                }
                Ok(())
            }
            Stmt::FunctionDef { params, body, .. } => {
                self.symbols.enter_scope();
                // Parameters are implicitly owned
                for param in params {
                    self.symbols.insert(&param.name, todo!(), OwnershipState::Owned);
                }
                for stmt in &body.stmts { self.check_stmt(stmt)?; }
                self.symbols.exit_scope();
                Ok(())
            }
            Stmt::If { condition, then_block, elifs, else_block } => {
                self.check_expr(condition)?;
                self.symbols.enter_scope();
                for stmt in &then_block.stmts { self.check_stmt(stmt)?; }
                self.symbols.exit_scope();
                for (_, block) in elifs {
                    self.symbols.enter_scope();
                    for stmt in &block.stmts { self.check_stmt(stmt)?; }
                    self.symbols.exit_scope();
                }
                if let Some(eb) = else_block {
                    self.symbols.enter_scope();
                    for stmt in &eb.stmts { self.check_stmt(stmt)?; }
                    self.symbols.exit_scope();
                }
                Ok(())
            }
            Stmt::While { condition, body } => {
                self.check_expr(condition)?;
                self.symbols.enter_scope();
                for stmt in &body.stmts { self.check_stmt(stmt)?; }
                self.symbols.exit_scope();
                Ok(())
            }
            Stmt::Return { value } => {
                if let Some(expr) = value { self.check_expr(expr)?; }
                Ok(())
            }
            Stmt::Expr { expr } => { self.check_expr(expr)?; Ok(()) }
            Stmt::Pass | Stmt::Unsafe { .. } => Ok(()),
            Stmt::ExternBlock { .. } => Ok(()), // no ownership to check
        }
    }

    fn check_expr(&mut self, expr: &Expr) -> Result<OwnershipState, BorrowError> {
        match expr {
            Expr::Ident(name) => {
                if let Some(sym) = self.symbols.lookup(name) {
                    if sym.ownership == OwnershipState::Moved {
                        return Err(BorrowError::new(format!("use of moved variable `{}`", name)));
                    }
                    Ok(sym.ownership.clone())
                } else {
                    // Variables not in symbol table are ARC-managed (no error)
                    Ok(OwnershipState::Owned)
                }
            }
            Expr::BinaryOp { left, right, .. } => {
                self.check_expr(left)?;
                self.check_expr(right)
            }
            Expr::Call { args, .. } => {
                for arg in args { self.check_expr(arg)?; }
                Ok(OwnershipState::Owned)
            }
            _ => Ok(OwnershipState::Owned), // literals are always owned
        }
    }
}
```

### Testing

```rust
#[test]
fn test_borrowck_owned_move_detected() {
    // `owned` variable moved then used should fail
    let src = "owned x = 1\ny = x\nz = x\n";
    // After parse, infer, and borrowck: should report use of moved value
}

#[test]
fn test_borrowck_arc_skipped() {
    // ARC variable (no `owned`) should not trigger borrow errors
    let src = "x = 1\ny = x\nz = x\n"; // no `owned`, so fine
}
```

### Depends On
Chunk 8 (type inference provides the typed AST).

### Milestone
**M9: "Ownership Core"** — The borrow checker validates move semantics for `owned` variables. ARC variables are silently skipped. The borrowck pass integrates into the pipeline after type inference.

---

## Chunk 10: Ownership / Borrow Checker — Complete (S3)

**Goal:** Complete the borrow checker with full scope tracking, move detection on function calls, and integration with the `unsafe` escape hatch. Add the `--emit-c` output path so all codegen still uses the C emitter from S1.

### Extensions to `src/borrowck/checker.rs`

```rust
impl BorrowChecker {
    /// Mark a variable as moved when it is passed by value to a function.
    pub fn check_call_moves(&mut self, args: &[Expr]) -> Result<(), BorrowError> {
        for arg in args {
            if let Expr::Ident(name) = arg {
                if let Some(sym) = self.symbols.lookup(name) {
                    if sym.ownership == OwnershipState::Owned {
                        self.symbols.mark_moved(name);
                    }
                }
            }
        }
        Ok(())
    }
}
```

### Pipeline Integration (`src/main.rs`)

```rust
fn compile_snap(source: &str, cli: &Cli) -> anyhow::Result<()> {
    // S1: Lex + Parse
    let mut parser = snap_compiler::parser::Parser::new(source)?;
    let program = parser.parse_program()?;

    // S2: Type Inference
    let inferrer = snap_compiler::semantic::analyze(&program)?;

    // S3: Borrow Check (only if any `owned` declarations exist)
    let mut borrowck = snap_compiler::borrowck::BorrowChecker::new();
    borrowck.check_program(&program)?;

    // Emit (C by default, LLVM if feature-gated)
    if cfg!(feature = "llvm") && (cli.emit_llvm || cli.jit) {
        let ir = snap_compiler::codegen::compile(&program, &inferrer)?;
        println!("{}", ir);
    } else {
        let c_code = snap_compiler::cg_emit::emit_program(&program)?;
        if let Some(path) = &cli.output {
            std::fs::write(path.with_extension("c"), &c_code)?;
        } else {
            println!("{}", c_code);
        }
    }
    Ok(())
}
```

### Testing

```rust
#[test]
fn test_borrowck_call_moves_owned() {
    let src = "owned x = 42\nprint_int(x)\nprint_int(x)\n"; // second call should fail
}

#[test]
fn test_borrowck_unsafe_escape() {
    let src = "unsafe:\n    x = 42\n    y = x\n    z = x\n"; // unsafe: no borrow checking
}
```

### Depends On
Chunk 9 (borrow checker core).

### Milestone
**M10: "Ownership Complete"** — Full ownership validation: moves on assignment, moves on function call arguments, scope-based tracking, and `unsafe` escape hatch. All codegen still goes through the C emitter (no LLVM dependency).

---

## Chunk 11: LLVM Backend — Codegen Context + Expression IR (S4, Optional)

**Goal:** Add LLVM backend as an optional codegen path (feature-gated behind `llvm`). Set up the `inkwell` codegen context and implement expression-to-LLVM-IR lowering. All code in this chunk is conditionally compiled with `#[cfg(feature = "llvm")]`.

### `src/codegen/context.rs`

```rust
#[cfg(feature = "llvm")] {
use inkwell::context::Context;
use inkwell::builder::Builder;
use inkwell::module::Module;
use inkwell::execution_engine::{ExecutionEngine, JitFunction};
use inkwell::OptimizationLevel;
use inkwell::targets::{Target, TargetMachine, InitializationConfig};

/// Wraps the LLVM objects needed for code generation
pub struct CodegenContext<'ctx> {
    pub context: &'ctx Context,
    pub module: Module<'ctx>,
    pub builder: Builder<'ctx>,
    pub execution_engine: Option<ExecutionEngine<'ctx>>,
}

impl<'ctx> CodegenContext<'ctx> {
    pub fn new(context: &'ctx Context, module_name: &str) -> Self { /* ... */ }
    pub fn init_jit(&mut self) -> Result<(), String> { /* ... */ }
    pub fn verify(&self) -> bool { self.module.verify().is_ok() }
    pub fn print_ir(&self) -> String { self.module.to_string() }
    pub fn optimize(&self) { /* O3 pass pipeline */ }
}
}
```

### `src/codegen/lower.rs` — Expression Lowering

```rust
#[cfg(feature = "llvm")] {
use crate::codegen::context::CodegenContext;
use crate::parser::ast::*;
use crate::semantic::{TypeInferrer, SnapType, PrimType};
use inkwell::values::{AnyValueEnum, IntValue, PointerValue};
use inkwell::AddressSpace;

pub struct AstLowerer<'ctx, 'a> {
    pub cg: &'a mut CodegenContext<'ctx>,
    pub inferrer: &'a TypeInferrer,
    pub stack_vars: std::collections::HashMap<String, PointerValue<'ctx>>,
}

impl<'ctx, 'a> AstLowerer<'ctx, 'a> {
    pub fn new(cg: &'a mut CodegenContext<'ctx>, inferrer: &'a TypeInferrer) -> Self { /* ... */ }
    pub fn lower_program(&mut self, program: &Program) -> Result<(), String> { /* ... */ }

    fn lower_expr(&mut self, expr: &Expr) -> Result<AnyValueEnum<'ctx>, String> {
        match expr {
            Expr::Literal(lit) => self.lower_literal(lit),
            Expr::Ident(name) => self.lower_ident(name),
            Expr::BinaryOp { left, op, right } => self.lower_binary_op(left, *op, right),
            Expr::UnaryOp { op, expr } => self.lower_unary_op(*op, expr),
            Expr::Call { function, args } => self.lower_call(function, args),
            Expr::Group(inner) => self.lower_expr(inner),
        }
    }

    fn lower_literal(&self, lit: &Literal) -> Result<AnyValueEnum<'ctx>, String> {
        match lit {
            Literal::Int(val) => Ok(self.cg.context.i64_type().const_int(*val as u64, false).as_any_value_enum()),
            Literal::Float(val) => Ok(self.cg.context.f64_type().const_float(*val).as_any_value_enum()),
            Literal::Bool(val) => Ok(self.cg.context.bool_type().const_int(*val as u64, false).as_any_value_enum()),
            Literal::Str(val) => { /* global string constant */ todo!() }
            Literal::None => Ok(self.cg.context.i8_type().ptr_type(AddressSpace::default()).const_null().as_any_value_enum()),
        }
    }

    fn lower_ident(&self, name: &str) -> Result<AnyValueEnum<'ctx>, String> { /* load from alloca */ }
    fn lower_assignment(&mut self, target: &Pattern, value: &Expr) -> Result<(), String> { /* alloca + store */ }
    fn lower_binary_op(&mut self, left: &Expr, op: BinaryOpKind, right: &Expr) -> Result<AnyValueEnum<'ctx>, String> { /* int add/sub/mul/div */ }
    fn lower_unary_op(&mut self, op: UnaryOpKind, expr: &Expr) -> Result<AnyValueEnum<'ctx>, String> { /* neg, not */ }
    fn lower_call(&mut self, function: &str, args: &[Expr]) -> Result<AnyValueEnum<'ctx>, String> { /* function lookup + call */ }
}
}
```

### `src/codegen/mod.rs`

```rust
#[cfg(feature = "llvm")] {
mod context;
mod lower;
pub use context::*;
pub use lower::*;

use crate::parser::ast::Program;
use crate::semantic::TypeInferrer;
use inkwell::context::Context;

/// Compile a Snap program to LLVM IR (requires `llvm` feature)
pub fn compile(program: &Program, inferrer: &TypeInferrer) -> Result<String, String> {
    let context = Context::create();
    let mut cg = CodegenContext::new(&context, "snap_program");
    let mut lower = AstLowerer::new(&mut cg, inferrer);
    lower.lower_program(program)?;
    cg.optimize();
    Ok(cg.print_ir())
}
}
```

### Testing

```rust
#[test]
#[cfg(feature = "llvm")]
fn test_codegen_llvm_int_literal() {
    // Same tests as before, but now feature-gated
}
```

### Depends On
Chunk 8 (type inference), Cargo.toml with `llvm` feature enabled.

### Milestone
**M11: "LLVM IR — Expressions"** — With `--features llvm`, the compiler can emit LLVM IR for Snap expressions. `snapc --emit-llvm file.snap` produces valid IR. Without the feature, the C emitter from S1 is used.

---

## Chunk 12: LLVM Backend — Complete + Binary Output (S4, Optional)

**Goal:** Complete the optional LLVM backend with function definitions, control flow, I/O intrinsics (printf), and native binary output via `TargetMachine::write_to_file`. All code is feature-gated behind `llvm`.

### `src/codegen/lower.rs` — Function, Control Flow, and Intrinsics

```rust
#[cfg(feature = "llvm")] {
impl AstLowerer {
    fn lower_function_def(&mut self, name: &str, params: &[Param], ret: &Option<Type>, body: &Block) -> Result<(), String> {
        // LLVM function signature, entry block, param allocas, body lowering
    }
    fn lower_if(&mut self, cond: &Expr, then: &Block, elifs: &[(Expr, Block)], else_: &Option<Block>) -> Result<(), String> {
        // LLVM basic blocks with conditional branch + PHI
    }
    fn lower_while(&mut self, cond: &Expr, body: &Block) -> Result<(), String> {
        // LLVM loop: cond block, loop block, after block
    }
    fn lower_intrinsic(&mut self, intrinsic: Intrinsic, args: &[Expr]) -> Result<AnyValueEnum<'ctx>, String> {
        // PrintInt -> printf("%d\n", val)
        // PrintStr -> printf("%s", str)
    }
}
}
```

### Binary Output (`src/codegen/binary.rs`)

```rust
#[cfg(feature = "llvm")] {
use inkwell::targets::{Target, TargetMachine, RelocMode, CodeModel, FileType, InitializationConfig};
use inkwell::module::Module;
use std::path::Path;

pub fn compile_to_binary(module: &Module, output_path: &str) -> Result<(), String> {
    Target::initialize_native(&InitializationConfig::default())?;
    let target_triple = TargetMachine::get_default_triple();
    let target = Target::from_triple(&target_triple).map_err(|e| e.to_string())?;
    let target_machine = target
        .create_target_machine(&target_triple, "generic", "", OptimizationLevel::Default, RelocMode::Default, CodeModel::Default)
        .ok_or("Failed to create target machine")?;
    target_machine.write_to_file(module, FileType::Object, Path::new(output_path))
        .map_err(|e| format!("Failed to write object file: {}", e))
}
}
```

### `src/main.rs` — Full Pipeline

```rust
fn main() -> anyhow::Result<()> {
    let cli = Cli::parse();
    let source = std::fs::read_to_string(&cli.file)?;

    // Parse + Infer + Borrowck
    let mut parser = snap_compiler::parser::Parser::new(&source)?;
    let program = parser.parse_program()?;
    let inferrer = snap_compiler::semantic::analyze(&program)?;
    let mut borrowck = snap_compiler::borrowck::BorrowChecker::new();
    borrowck.check_program(&program)?;

    // Codegen: C by default, LLVM when feature-gated
    #[cfg(feature = "llvm")]
    if cli.emit_llvm || cli.jit {
        let context = inkwell::context::Context::create();
        let mut cg = snap_compiler::codegen::CodegenContext::new(&context, "snap_program");
        let mut lower = snap_compiler::codegen::AstLowerer::new(&mut cg, &inferrer);
        lower.lower_program(&program)?;
        if let Some(path) = &cli.output {
            snap_compiler::codegen::compile_to_binary(&cg.module, &path.to_string_lossy())?;
        } else {
            println!("{}", cg.print_ir());
        }
        return Ok(());
    }

    // Fallback: C emitter (always available)
    let c_code = snap_compiler::cg_emit::emit_program(&program)?;
    if let Some(path) = &cli.output {
        std::fs::write(path.with_extension("c"), &c_code)?;
    } else {
        println!("{}", c_code);
    }
    Ok(())
}
```

### Testing

```rust
#[test]
#[cfg(feature = "llvm")]
fn test_llvm_function_def() {
    let src = "def add(x: int, y: int) -> int:\n    return x + y\n";
    let prog = Parser::new(src).unwrap().parse_program().unwrap();
    let inferrer = analyze(&prog).unwrap();
    let ir = compile(&prog, &inferrer).unwrap();
    assert!(ir.contains("define i64 @add"));
}

#[test]
fn test_c_emitter_fallback() {
    // C emitter works without any LLVM feature flag
    let src = "x = 42\n";
    let prog = Parser::new(src).unwrap().parse_program().unwrap();
    let c = emit_program(&prog).unwrap();
    assert!(c.contains("int64_t x = 42;"));
}
```

### Depends On
Chunk 11 (LLVM codegen context + expression IR).

### Milestone
**M12: "Full Pipeline"** — The Snap compiler supports two codegen paths:
1. **Default (S1):** C emitter via `cc` crate — no LLVM dependency, compiles to native binary via system C compiler
2. **LLVM (S4, optional):** `cargo build --features llvm` enables `--emit-llvm`, JIT, and LLVM-optimized native output
All type inference (S2) and ownership (S3) passes run regardless of codegen backend.

---

## Summary: Milestone Checkpoints

| # | Milestone | Chunks | Stage | Max Effort (LLM rounds) |
|---|---|---|---|---|---|
| M1 | "It Compiles!" — Project scaffold, cargo check passes | Chunk 1 | S1 | 1-2 |
| M2 | "Tokens Defined" — All token types, cursor iterator | Chunk 2 | S1 | 1-2 |
| M3 | "Lexer + Parser Complete" — Full lexer with indentation + AST parser | Chunk 3 | S1 | 2-3 |
| M4 | "C Emitter — Expressions" — Expression-to-C translation | Chunk 4 | S1 | 2-3 |
| M5 | "C Emitter — Statements" — Statement-to-C translation | Chunk 5 | S1 | 2-3 |
| M6 | "C Emitter — Full Program" — Functions, extern, --emit-c | Chunk 6 | S1 | 2-3 |
| M7 | "Symbols Tracked" — Symbol table with scope nesting + Dynamic | Chunk 7 | S2 | 1-2 |
| M8 | "Types Inferred" — Hindley-Milner type inference engine + Dynamic | Chunk 8 | S2 | 3-4 |
| M9 | "Ownership Core" — ARC default, owned keyword borrowck | Chunk 9 | S3 | 2-3 |
| M10 | "Ownership Complete" — Full borrowck + unsafe escape | Chunk 10 | S3 | 2-3 |
| M11 | "LLVM IR — Expressions" — LLVM backend (optional, feature-gated) | Chunk 11 | S4 | 2-3 |
| M12 | "Full Pipeline" — Dual codegen: C default, LLVM optional | Chunk 12 | S4 | 2-3 |

**Total estimated LLM rounds to complete compiler: 24-36 (S1: 12-18, S2: 5-7, S3: 4-6, S4: 4-6).**

---

## Error Handling Patterns (for all chunks)

Use `thiserror` for error types:

```rust
#[derive(Debug, thiserror::Error)]
pub enum CompilerError {
    #[error("Lex error at {span:?}: {message}")]
    Lex { message: String, span: Span },

    #[error("Parse error at {span:?}: {message}")]
    Parse { message: String, span: Span },

    #[error("Type error at {span:?}: {message}")]
    Type { message: String, span: Span },

    #[error("Borrow error at {span:?}: {message}")]
    Borrow { message: String, span: Span },

    #[error("Codegen error: {0}")]
    Codegen(String),

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
}
```

---

## Concluding Notes

This 12-chunk plan builds the Snap compiler in four incremental stages. At each milestone, you have a working, testable artifact:

**S1 (Chunks 1–6) = C-Transpiler Core**: Lex → Parse → Emit C. You can run `snapc --emit-c file.snap` and get a compilable `.c` file. No type checking, no ownership — just syntax-directed translation.

**S2 (Chunks 7–8) = Type Inference**: Add Hindley-Milner type inference with `Dynamic` as an escape hatch. All inferred types are used by the C emitter for correct C type annotations.

**S3 (Chunks 9–10) = Memory Safety**: ARC by default, `owned` keyword enables per-variable ownership/borrow checking. The borrow checker validates moves for `owned` variables; ARC variables are not checked.

**S4 (Chunks 11–12) = Optional LLVM Backend**: Feature-gated behind `llvm` flag. Replaces the C emitter with direct LLVM IR generation. Enables `--emit-llvm`, JIT, and optimized native binaries via LLVM's optimization pipeline.

The most challenging individual chunk is Chunk 8 (type inference). If you encounter difficulties, simplify to a single-pass local type inference (no constraints/unification, just assume types from literals and propagate through expressions) and defer full Hindley-Milner to a later refinement pass.

Start with Chunk 1 and proceed in order. Each chunk's tests must pass before moving to the next. Without the `llvm` feature, the compiler has zero LLVM dependency — only `cc` and a system C compiler are needed.
