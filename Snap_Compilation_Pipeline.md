# Snap Compilation Pipeline Design
**Role:** LLVM Expert & Compiler Architect
**Target Architecture:** LLVM IR $\rightarrow$ Machine Code
**Implementation Language:** Rust (Chosen for its native alignment with Snap's Ownership/Borrowing model)

To achieve C-like performance, the Snap compiler must move as much computation as possible from runtime to compile-time. The pipeline is designed to transform high-level Pythonic ergonomics into low-level, cache-friendly LLVM IR.

---

## 1. High-Level Compilation Pipeline

The compiler uses a **dual-path strategy**:
- **Stage 1 (primary):** C transpilation — always available, produces `.c` files compiled by `clang`/`gcc`.
- **Stage 4 (optional):** LLVM IR codegen — feature-gated behind `llvm-backend` feature.

Primary pipeline (Stage 1 — C Transpilation):
`Source Code` $\rightarrow$ `Lexer` $\rightarrow$ `Parser (AST)` $\rightarrow$ `Semantic Analyzer (Type Inference)` $\rightarrow$ `C Emitter` $\rightarrow$ `clang/gcc -O3` $\rightarrow$ `Binary`

Optional LLVM pipeline (Stage 4):
`Source Code` $\rightarrow$ `Lexer` $\rightarrow$ `Parser (AST)` $\rightarrow$ `Semantic Analyzer` $\rightarrow$ `LLVM IR Generator` $\rightarrow$ `LLVM Optimizer` $\rightarrow$ `Backend/Binary`

### Phase Detail:
1.  **Frontend:** Converts whitespace-significant source into a concrete token stream, then an Abstract Syntax Tree (AST).
2.  **The "Intelligence" Layer (Middle-end):** This is where Snap differs from Python. It performs Global Type Inference (GTI) and optionally validates Ownership/Lifetime constraints (only for `owned`-annotated code).
3.  **C Lowering (default):** Maps AST nodes to C source text. Since Snap uses flat data layouts, emitted C avoids "boxing" variables. Stack and ARC-managed allocations map directly to C local variables or retain/release pairs.
4.  **C Compilation:** Delegates to `clang` or `gcc -O3` for native code generation — Snap is a "source-to-source" compiler by default.
5.  **LLVM Path (optional, feature `llvm-backend`):** Uses `inkwell` to emit LLVM IR, runs LLVM passes (O3), and produces object files via `llc`.

---

## 2. AST Node Definitions
The AST must preserve enough metadata for the Borrow Checker to validate lifetimes and for the GTI to resolve types.

```rust
enum AstNode {
    // Program Level
    Module(Vec<Statement>),
    
    // Statements
    Statement(Stmt),
    Stmt::FunctionDef {
        name: String,
        params: Vec<Param>,
        return_type: Type,
        body: Block,
    },
    Stmt::Assignment { 
        target: String, 
        value: Expr, 
        explicit_type: Option<Type> 
    },
    Stmt::If { 
        condition: Expr, 
        then_block: Block, 
        else_block: Option<Block> 
    },

    // Expressions
    Expr::BinaryOp { left: Box<Expr>, op: Op, right: Box<Expr> },
    Expr::UnaryOp { op: Op, expr: Box<Expr> },
    Expr::Call { function: String, args: Vec<Expr> },
    Expr::Literal(Lit),
    Expr::Identifier(String),
    Expr::RegionBlock { body: Block }, // Maps to 'with region():'
}

enum Type {
    Primitive(PrimType), // int, float, bool, str
    List(Box<Type>),     // list[T]
    Dict(Box<Type>, Box<Type>), // dict[K, V]
    Custom(String),      // User-defined traits/structs
    Inferred,            // Placeholder for GTI
}
```

---

## 3. Symbol Table & Type Environment
The symbol table is not a simple map; it is a **Scoped Type Environment** that tracks ownership state and lifetimes.

### Structure:
*   **Scope Stack:** A stack of hash maps `Vec<HashMap<String, Symbol>>`.
*   **Symbol Metadata:**
    *   `Type`: The resolved static type.
    *   `OwnershipState`: (Owned | Borrowed | Moved).
    *   `Lifetime`: A unique identifier linking the variable to its allocation region or owner.
    *   `StorageClass`: (Stack | Heap | ArcManaged | RegionArena).  
        **ARC-managed** (`ArcManaged`) is the default storage for heap-allocated types (e.g. `list[T]`, `dict[K,V]`, `str`). Ownership tracking (`Owned | Borrowed | Moved`) is only enforced when a variable is explicitly annotated `owned`; otherwise the compiler emits ARC retain/release calls automatically.

---

## 4. Mapping Snap $\rightarrow$ LLVM IR / C
The lowering process ensures that "Python-like" syntax does not result in "Python-like" overhead.

| Snap Construct | C Implementation (default) | LLVM IR Implementation (optional) | Performance Note |
| :--- | :--- | :--- | :--- |
| `int`, `float` | `int64_t`, `double` | `i64`, `double` | Direct mapping to machine registers. |
| `list[T]` | `struct { T *ptr; size_t len; size_t cap; }` | `struct { ptr* T, size_t len, size_t cap }` | Flat array layout; no object boxing. |
| `str` | `struct { char *ptr; size_t len; }` (ARC-managed) | `struct { i8*, i64 }` | ARC retain/release embedded inline. |
| `def func()` | `return_type func(params)` | `@func` with calling convention `fastcc` | Inlined where possible by C/LLVM. |
| Ownership Move (owned) | `memcpy(&dst, &src, sizeof(T)); zero(&src)` | `memcpy` (small) or pointer swap | Zero-overhead transfer of responsibility; only checked for `owned` vars. |
| ARC-managed object | Retain on copy: `arc_retain(ptr)`; Release on drop: `arc_release(ptr)` | Retain/release as intrinsic calls | Default for non-`owned` heap types; no borrow checker involvement. |
| Region/Arena | Pointer bump: `arena->ptr += size; return old` | `alloca` in region block $\rightarrow$ custom allocator | Single pointer bump; $O(1)$ free. |
| `dynamic` type | `void*` (with optional type tag `struct { void *ptr; int type_id; }`) | `i8*` or `{ i8*, i64 }` | Skips static type checking; casts inserted at use sites. |

---

## 5. Critical Optimization Passes
To reach C performance, the following optimization strategies are employed. When using the C backend, `gcc -O3` / `clang -O3` handles most of these automatically. When using the optional LLVM backend, explicit LLVM passes are used.

1.  **SROA (Scalar Replacement of Aggregates):** Breaks apart small structs/tuples and puts them directly into registers rather than on the stack. C compilers do this at `-O1+`; LLVM has `mem2reg` / `sroa`.
2.  **Devirtualization:** Converts Trait-based indirect calls (vtable) into direct function calls if the concrete type is known at compile time. C compilers apply indirect call promotion; LLVM uses `-fstrict-vtable-pointers`.
3.  **Escape Analysis:** Aggressively promotes heap allocations to stack allocations if the variable does not "escape" the current scope. LLVM uses `-mllvm -enable-escape-analysis`; GCC uses `-fstack-reuse`.
4.  **Region-to-Stack Promotion:** If a `region()` block contains only short-lived objects, the compiler transforms the arena allocation into a single large stack frame allocation.
5.  **Inlining & Constant Folding:** Standard `-O3` in GCC/Clang, or LLVM `-inline` pass.
6.  **ARC Optimization:** Remove retain/release pairs when the compiler can prove both happen within the same scope without intervening side effects.

**Note:** The borrow checker is only active for variables annotated with `owned`. All other variables use ARC (Automatic Reference Counting) which emits retain/release at compile time with no runtime borrow-checking overhead. The borrow checker itself is a static analysis pass — it runs before codegen and does not affect runtime performance.

---

## 6. Proposed Project Structure (Rust)
```text
snap-compiler/
├── Cargo.toml
├── src/
│   ├── main.rs                # CLI Entry point (--emit-c / --emit-llvm flags)
│   ├── lib.rs                 # Library root
│   ├── lexer/                 # Indentation-aware lexer
│   │   ├── mod.rs
│   │   └── token.rs           # INDENT/DEDENT logic
│   ├── parser/                # EBNF implementation -> AST
│   │   ├── mod.rs
│   │   └── ast.rs             # Node definitions
│   ├── semantic/              # The "Intelligence" Layer
│   │   ├── mod.rs
│   │   ├── gti.rs             # Global Type Inference (Hindley-Milner)
│   │   ├── borrow_checker.rs   # Lifetime & Affine type validation (only active for `owned`)
│   │   └── symbol_table.rs    # Scoped environment (ARC default)
│   ├── c_emit/                # C Transpilation Backend (Stage 1, always on)
│   │   ├── mod.rs
│   │   ├── emit_expr.rs       # Expr -> C code string
│   │   ├── emit_stmt.rs       # Stmt -> C code string
│   │   ├── emit_type.rs       # SnapType -> C type string
│   │   └── emit_program.rs    # Orchestrator: AST -> .c file
│   ├── codegen/               # LLVM IR Generation (Stage 4, feature-gated)
│   │   ├── mod.rs
│   │   ├── llvm_context.rs    # Wrapper for LLVM tools
│   │   └── lowering.rs        # AST -> IR mapping
│   ├── error.rs               # Compiler error types
│   └── optimizer/             # Custom LLVM Pass definitions
│       ├── mod.rs
│       └── region_pass.rs     # Arena optimization logic
└── tests/                     # Integration tests (Snap source vs C binary)
    ├── first_light.rs
    ├── hello_world.rs
    └── integration.rs
```

---

## 7. C Transpilation Backend

The C emitter is the **default and primary codegen backend**. It transforms the typed AST into C source text, then delegates to an external C compiler (clang/gcc) for native code generation. LLVM codegen is optional and feature-gated.

### 7.1 Snap Type → C Type Mapping

| Snap Type | C Type | Notes |
|:---|:---|:---|
| `int` | `int64_t` | `<stdint.h>` |
| `float` | `double` | |
| `bool` | `bool` | `<stdbool.h>` |
| `str` | `snap_string_t` | `struct { char *ptr; size_t len; }` with ARC |
| `list[T]` | `snap_list_t(T)` | `struct { T *ptr; size_t len; size_t cap; }` with ARC |
| `dict[K,V]` | `snap_dict_t(K,V)` | Opaque hash-table struct with ARC |
| `none` | `void` | Empty return / no value |
| function type | C function pointer | `ret_type (*name)(params)` |
| `dynamic` | `void*` | Optional struct tag `snap_dyn_t { void *ptr; int type_id; }` |
| user struct | C `struct` | Same field layout; no padding divergence |

### 7.2 Code Generation Strategy

The emitter follows a **recursive AST walk** that produces a flat `String` buffer:

```
AST Node (Expr / Stmt)
    ↓
emit_*() function returns String
    ↓
emit_program.rs concatenates into a valid .c file
    ↓
write to <output>.c
```

- **`emit_expr.rs`**: Recursively walks `Expr` nodes, produces a C expression string (e.g. `(a + b)`, `snap_list_get(&list, idx)`)
- **`emit_stmt.rs`**: Walks `Stmt` nodes, produces C statement strings with indentation
- **`emit_type.rs`**: Maps `SnapType` to C type strings, including struct definitions for custom types
- **`emit_program.rs`**: Top-level orchestrator that emits `#include` headers, type forward-declarations, and the `main()` function

Snap's indentation-sensitive blocks are emitted as C `{ }` blocks with proper nesting.

### 7.3 Ownership Moves → C (`memcpy`)

When a variable is annotated `owned`, ownership moves become explicit `memcpy` + zero-out in C:

```c
// Snap:  let y = x   (x: owned list[int])
// C:     snap_list_t y;
//        memcpy(&y, &x, sizeof(snap_list_t));
//        memset(&x, 0, sizeof(snap_list_t));  // x is moved
```

For types that are **not** `owned` (the default), moves become ARC retain/release (see below).

### 7.4 ARC Implementation (Inline Retain/Release)

ARC (Automatic Reference Counting) is the **default memory management strategy**. Every heap-allocated type (`list[T]`, `dict[K,V]`, `str`) carries a `refcount` field. The C emitter inserts retain/release calls at compile time:

```c
// Snap:  let b = a          (a: list[int], default ARC)
// C:     snap_list_t b = a;
//        snap_list_retain(&b);   // +1 retain

// At end of scope (implicit drop):
//        snap_list_release(&b);  // -1 release, free if 0
```

The generated C code contains the following helpers (emitted once per compilation unit):

```c
static inline void snap_list_retain(snap_list_t *l) {
    if (l->ptr) __sync_fetch_and_add(&l->rc, 1);
}
static inline void snap_list_release(snap_list_t *l) {
    if (l->ptr && __sync_sub_and_fetch(&l->rc, 1) == 0) {
        free(l->ptr);
        l->ptr = NULL;
        l->len = 0;
        l->cap = 0;
    }
}
```

All retain/release pairs are inserted during the AST → C walk. An optional ARC optimization pass removes retain+release pairs when both happen within the same scope with no intervening side effects.

### 7.5 Extern Blocks: `extern from`

Snap `extern from` blocks map to C `#include` directives and function declarations:

```python
extern from "stdio.h":
    def printf(fmt: str): int
```

Emits:

```c
#include <stdio.h>
int64_t printf(snap_string_t fmt);
```

The `extern from` handler in `emit_program.rs`:
1. Emits `#include <header>` at the top of the generated `.c` file.
2. For each declared function, emits a C function declaration with the translated types.
3. No body is emitted — the C linker resolves the symbol.

### 7.6 `dynamic` Type Handling

Variables declared as `dynamic` skip all static type checking and are emitted as `void*`:

```c
// Snap:  let x: dynamic = some_value
// C:     void *x = (void*)&some_value;

// Usage: let y: int = x as int
// C:     int64_t y = *(int64_t*)x;
```

An optional type tag struct can be enabled (`--dynamic-tagged`):
```c
typedef struct {
    void *ptr;
    int type_id;  // 0=unknown, 1=int, 2=float, 3=str, ...
} snap_dynamic_t;
```

---

## 8. Implementation Roadmap

The following 10 chunks form a strict sequential build. Each chunk depends on the previous. **Do not skip chunks** — each verification step must pass before proceeding.

---

### Chunk 1: Project Scaffold & Cargo.toml

**Goal:** Create the Rust project skeleton with all dependencies so `cargo build` succeeds.

**Files to create:**

`snap-compiler/Cargo.toml`:
```toml
[package]
name = "snap-compiler"
version = "0.1.0"
edition = "2021"

[dependencies]
inkwell = { version = "0.9", features = ["llvm18-0"] }
clap = { version = "4.5", features = ["derive"] }
thiserror = "2"
anyhow = "1"
log = "0.4"
env_logger = "0.11"
logos = "0.15"

[dev-dependencies]
pretty_assertions = "1"

[profile.release]
lto = true
codegen-units = 1
opt-level = 3
```

`snap-compiler/src/lexer/mod.rs`:
```rust
pub mod token;
```

`snap-compiler/src/lexer/token.rs`:
```rust
use std::fmt;

#[derive(Debug, Clone, PartialEq)]
pub enum TokenKind {
    // Whitespace sentinels
    Indent(u32),
    Dedent(u32),
    Newline,

    // Identifiers & keywords
    Identifier(String),
    Def,
    If,
    Elif,
    Else,
    While,
    For,
    In,
    Return,
    True,
    False,
    None,
    Let,
    Mut,
    Region,
    And,
    Or,
    Not,

    // Literals
    IntLiteral(i64),
    FloatLiteral(f64),
    StringLiteral(String),
    BoolLiteral(bool),

    // Operators
    Plus,       // +
    Minus,      // -
    Star,       // *
    Slash,      // /
    Percent,    // %
    Eq,         // =
    EqEq,       // ==
    Bang,       // !
    BangEq,     // !=
    Lt,         // <
    Gt,         // >
    LtEq,       // <=
    GtEq,       // >=
    Ampersand,  // &
    Pipe,       // |
    Arrow,      // ->

    // Delimiters
    LParen,     // (
    RParen,     // )
    LBracket,   // [
    RBracket,   // ]
    LBrace,     // {
    RBrace,     // }
    Comma,      // ,
    Colon,      // :
    Dot,        // .
    Semi,       // ;

    // Special
    EOF,
}

#[derive(Debug, Clone)]
pub struct Token {
    pub kind: TokenKind,
    pub lexeme: String,
    pub line: usize,
    pub column: usize,
}

impl Token {
    pub fn new(kind: TokenKind, lexeme: String, line: usize, column: usize) -> Self {
        Self { kind, lexeme, line, column }
    }
}

impl fmt::Display for Token {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{:?}(`{}`) @ {}:{}", self.kind, self.lexeme, self.line, self.column)
    }
}
```

`snap-compiler/src/error.rs`:
```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum SnapError {
    #[error("Lexical error at {line}:{col}: {message}")]
    Lexical { message: String, line: usize, col: usize },

    #[error("Parse error at {line}:{col}: {message}")]
    Parse { message: String, line: usize, col: usize },

    #[error("Type error at {line}:{col}: {message}")]
    TypeError { message: String, line: usize, col: usize },

    #[error("Borrow error at {line}:{col}: {message}")]
    Borrow { message: String, line: usize, col: usize },

    #[error("Codegen error: {0}")]
    Codegen(String),

    #[error("{0}")]
    General(String),
}

pub type SnapResult<T> = Result<T, SnapError>;
```

`snap-compiler/src/lib.rs`:
```rust
pub mod lexer;
pub mod parser;
pub mod semantic;
pub mod codegen;
pub mod optimizer;
pub mod error;
```

`snap-compiler/src/main.rs`:
```rust
use clap::Parser;

#[derive(Parser)]
#[command(name = "snapc", version, about = "Snap language compiler")]
struct Cli {
    #[arg(short, long)]
    input: String,

    #[arg(short, long, default_value = "o")]
    output: Option<String>,

    #[arg(long, default_value = "false")]
    emit_llvm: bool,

    #[arg(long, default_value = "false")]
    print_ast: bool,
}

fn main() -> anyhow::Result<()> {
    env_logger::init();
    let cli = Cli::parse();
    eprintln!("Snap compiler v{} - input: {}", env!("CARGO_PKG_VERSION"), cli.input);
    Ok(())
}
```

`snap-compiler/src/parser/mod.rs`:
```rust
pub mod ast;
```

`snap-compiler/src/parser/ast.rs`:
```rust
// Stub — populated in Chunk 3
```

`snap-compiler/src/semantic/mod.rs`:
```rust
pub mod gti;
pub mod borrow_checker;
pub mod symbol_table;
```

`snap-compiler/src/semantic/symbol_table.rs`:
```rust
// Stub
```

`snap-compiler/src/semantic/gti.rs`:
```rust
// Stub
```

`snap-compiler/src/semantic/borrow_checker.rs`:
```rust
// Stub
```

`snap-compiler/src/codegen/mod.rs`:
```rust
pub mod llvm_context;
pub mod lowering;
```

`snap-compiler/src/codegen/llvm_context.rs`:
```rust
// Stub
```

`snap-compiler/src/codegen/lowering.rs`:
```rust
// Stub
```

`snap-compiler/src/optimizer/mod.rs`:
```rust
pub mod region_pass;
```

`snap-compiler/src/optimizer/region_pass.rs`:
```rust
// Stub
```

**Verification:**
```bash
cd snap-compiler && cargo build
```
Expected: Clean compile with warnings about unused stubs. No errors.

---

### Chunk 2: Token System & Lexer

**Goal:** A fully functioning, indentation-aware lexer that converts Snap source text into a stream of `Token`.

**Depends on:** Chunk 1 (project must compile)

**File: `src/lexer/mod.rs`** (replace the stub):
```rust
mod token;
pub use token::*;

use std::iter::Iterator;

#[derive(Debug)]
pub struct Lexer {
    chars: Vec<char>,
    pos: usize,
    line: usize,
    col: usize,
    indent_stack: Vec<u32>,
    pending_tokens: Vec<Token>,
    at_line_start: bool,
}

impl Lexer {
    pub fn new(source: &str) -> Self {
        Self {
            chars: source.chars().collect(),
            pos: 0,
            line: 1,
            col: 1,
            indent_stack: vec![0],
            pending_tokens: Vec::new(),
            at_line_start: true,
        }
    }

    fn peek(&self, ahead: usize) -> Option<char> {
        self.chars.get(self.pos + ahead).copied()
    }

    fn advance(&mut self) -> Option<char> {
        let c = self.chars.get(self.pos).copied();
        if c.is_some() {
            self.pos += 1;
            if c == Some('\n') {
                self.line += 1;
                self.col = 1;
            } else {
                self.col += 1;
            }
        }
        c
    }

    fn skip_whitespace(&mut self) {
        while let Some(c) = self.peek(0) {
            if c == ' ' || c == '\t' || c == '\r' {
                self.advance();
            } else {
                break;
            }
        }
    }

    fn handle_indent(&mut self, indent: u32) {
        let current = *self.indent_stack.last().unwrap();
        if indent > current {
            self.indent_stack.push(indent);
            self.pending_tokens.push(Token::new(
                TokenKind::Indent(indent),
                String::new(),
                self.line,
                self.col,
            ));
        } else if indent < current {
            while let Some(top) = self.indent_stack.last() {
                if *top == indent {
                    break;
                }
                self.indent_stack.pop();
                self.pending_tokens.push(Token::new(
                    TokenKind::Dedent(0),
                    String::new(),
                    self.line,
                    self.col,
                ));
            }
        }
    }

    fn read_string(&mut self, quote: char) -> Result<String, SnapError> {
        let mut s = String::new();
        loop {
            match self.advance() {
                None => {
                    return Err(SnapError::Lexical {
                        message: "Unterminated string literal".into(),
                        line: self.line,
                        col: self.col,
                    });
                }
                Some(c) if c == quote => break,
                Some('\\') => {
                    match self.advance() {
                        Some('n') => s.push('\n'),
                        Some('t') => s.push('\t'),
                        Some('\\') => s.push('\\'),
                        Some('"') => s.push('"'),
                        Some(c) => s.push(c),
                        None => break,
                    }
                }
                Some(c) => s.push(c),
            }
        }
        Ok(s)
    }

    fn read_number(&mut self, first: char) -> Token {
        let mut num_str = String::new();
        num_str.push(first);
        let mut is_float = false;
        while let Some(c) = self.peek(0) {
            if c.is_ascii_digit() {
                num_str.push(c);
                self.advance();
            } else if c == '.' {
                is_float = true;
                num_str.push(c);
                self.advance();
            } else {
                break;
            }
        }
        let kind = if is_float {
            TokenKind::FloatLiteral(num_str.parse::<f64>().unwrap_or(0.0))
        } else {
            TokenKind::IntLiteral(num_str.parse::<i64>().unwrap_or(0))
        };
        Token::new(kind, num_str, self.line, self.col)
    }

    fn read_identifier(&mut self, first: char) -> Token {
        let mut ident = String::new();
        ident.push(first);
        while let Some(c) = self.peek(0) {
            if c.is_alphanumeric() || c == '_' {
                ident.push(c);
                self.advance();
            } else {
                break;
            }
        }
        let kind = match ident.as_str() {
            "def" => TokenKind::Def,
            "if" => TokenKind::If,
            "elif" => TokenKind::Elif,
            "else" => TokenKind::Else,
            "while" => TokenKind::While,
            "for" => TokenKind::For,
            "in" => TokenKind::In,
            "return" => TokenKind::Return,
            "true" => TokenKind::BoolLiteral(true),
            "false" => TokenKind::BoolLiteral(false),
            "none" => TokenKind::None,
            "let" => TokenKind::Let,
            "mut" => TokenKind::Mut,
            "region" => TokenKind::Region,
            "and" => TokenKind::And,
            "or" => TokenKind::Or,
            "not" => TokenKind::Not,
            _ => TokenKind::Identifier(ident.clone()),
        };
        Token::new(kind, ident, self.line, self.col)
    }

    fn lex_operator(&mut self, c: char) -> Token {
        let kind = match c {
            '+' => TokenKind::Plus,
            '-' => {
                if self.peek(0) == Some('>') {
                    self.advance();
                    TokenKind::Arrow
                } else {
                    TokenKind::Minus
                }
            }
            '*' => TokenKind::Star,
            '/' => TokenKind::Slash,
            '%' => TokenKind::Percent,
            '=' => {
                if self.peek(0) == Some('=') {
                    self.advance();
                    TokenKind::EqEq
                } else {
                    TokenKind::Eq
                }
            }
            '!' => {
                if self.peek(0) == Some('=') {
                    self.advance();
                    TokenKind::BangEq
                } else {
                    TokenKind::Bang
                }
            }
            '<' => {
                if self.peek(0) == Some('=') {
                    self.advance();
                    TokenKind::LtEq
                } else {
                    TokenKind::Lt
                }
            }
            '>' => {
                if self.peek(0) == Some('=') {
                    self.advance();
                    TokenKind::GtEq
                } else {
                    TokenKind::Gt
                }
            }
            '&' => TokenKind::Ampersand,
            '|' => TokenKind::Pipe,
            '(' => TokenKind::LParen,
            ')' => TokenKind::RParen,
            '[' => TokenKind::LBracket,
            ']' => TokenKind::RBracket,
            '{' => TokenKind::LBrace,
            '}' => TokenKind::RBrace,
            ',' => TokenKind::Comma,
            ':' => TokenKind::Colon,
            '.' => TokenKind::Dot,
            ';' => TokenKind::Semi,
            _ => unreachable!("Unknown character: {}", c),
        };
        Token::new(kind, c.to_string(), self.line, self.col)
    }

    pub fn tokenize(mut self) -> Result<Vec<Token>, SnapError> {
        let mut tokens = Vec::new();
        while let Some(tok) = self.next() {
            let tok = tok?;
            let is_eof = tok.kind == TokenKind::EOF;
            tokens.push(tok);
            if is_eof {
                break;
            }
        }
        Ok(tokens)
    }
}

impl Iterator for Lexer {
    type Item = Result<Token, SnapError>;

    fn next(&mut self) -> Option<Self::Item> {
        // Drain pending tokens (from indent handling) first
        if !self.pending_tokens.is_empty() {
            return Some(Ok(self.pending_tokens.remove(0)));
        }

        loop {
            let c = self.advance()?;

            // Handle newlines and indentation
            if c == '\n' {
                let saved_line = self.line - 1;
                self.at_line_start = true;
                return Some(Ok(Token::new(TokenKind::Newline, "\n".into(), saved_line, self.col)));
            }

            if self.at_line_start && c.is_whitespace() {
                // Compute indent level for this line
                let mut indent: u32 = 0;
                if c == ' ' {
                    indent = 1;
                    while self.peek(0) == Some(' ') {
                        self.advance();
                        indent += 1;
                    }
                } else if c == '\t' {
                    indent = 4;
                    while self.peek(0) == Some('\t') {
                        self.advance();
                        indent += 4;
                    }
                }
                self.handle_indent(indent);
                self.at_line_start = false;
                if !self.pending_tokens.is_empty() {
                    return Some(Ok(self.pending_tokens.remove(0)));
                }
                // Continue to regular char processing
                // Actually we ate the whitespace, so continue to next char
                continue;
            }

            if c.is_whitespace() && c != '\n' {
                // Inline whitespace — skip
                continue;
            }

            // Comments
            if c == '#' {
                while self.peek(0).map_or(false, |c| c != '\n') {
                    self.advance();
                }
                continue; // Will hit newline next
            }

            self.at_line_start = false;

            // String literals
            if c == '"' || c == '\'' {
                match self.read_string(c) {
                    Ok(s) => return Some(Ok(Token::new(TokenKind::StringLiteral(s), format!("\"{}\"", c), self.line, self.col))),
                    Err(e) => return Some(Err(e)),
                }
            }

            // Numbers
            if c.is_ascii_digit() {
                return Some(Ok(self.read_number(c)));
            }

            // Identifiers and keywords
            if c.is_alphabetic() || c == '_' {
                return Some(Ok(self.read_identifier(c)));
            }

            // Operators and delimiters
            if "+-*/%=!<>&|()[]{}.,;:".contains(c) {
                return Some(Ok(self.lex_operator(c)));
            }

            // Skip unknown (should not happen in valid Snap)
            continue;
        }

        // EOF — emit dedents to return to 0
        while self.indent_stack.len() > 1 {
            self.indent_stack.pop();
            self.pending_tokens.push(Token::new(
                TokenKind::Dedent(0),
                String::new(),
                self.line,
                self.col,
            ));
        }
        if !self.pending_tokens.is_empty() {
            return Some(Ok(self.pending_tokens.remove(0)));
        }
        Some(Ok(Token::new(TokenKind::EOF, String::new(), self.line, self.col)))
    }
}
```

**Verification:**
```bash
cd snap-compiler && cargo build
```

Then create `tests/lexer_test.rs`:
```rust
use snap_compiler::lexer::{Lexer, TokenKind};

#[test]
fn test_simple_tokens() {
    let source = "let x = 5 + 3";
    let lexer = Lexer::new(source);
    let tokens = lexer.tokenize().unwrap();
    let kinds: Vec<_> = tokens.iter().map(|t| t.kind.clone()).collect();
    assert_eq!(kinds, vec![
        TokenKind::Let,
        TokenKind::Identifier("x".into()),
        TokenKind::Eq,
        TokenKind::IntLiteral(5),
        TokenKind::Plus,
        TokenKind::IntLiteral(3),
        TokenKind::EOF,
    ]);
}

#[test]
fn test_indentation() {
    let source = "def foo:\n    let x = 1\n    let y = 2\n";
    let lexer = Lexer::new(source);
    let tokens = lexer.tokenize().unwrap();
    let kinds: Vec<_> = tokens.iter().map(|t| t.kind.clone()).collect();
    assert!(kinds.contains(&TokenKind::Def));
    assert!(kinds.contains(&TokenKind::Indent(4)));
    assert!(kinds.contains(&TokenKind::Dedent(0)));
}
```
```bash
cd snap-compiler && cargo test --test lexer_test
```

---

### Chunk 3: Abstract Syntax Tree Definitions

**Goal:** Define the complete AST node types with source location metadata.

**Depends on:** Chunk 1

**File: `src/parser/ast.rs`**:
```rust
use crate::lexer::TokenKind;

pub type Block = Vec<Stmt>;
pub type Program = Module;

#[derive(Debug, Clone)]
pub struct Module {
    pub stmts: Vec<Stmt>,
    pub span: Span,
}

#[derive(Debug, Clone)]
pub struct Span {
    pub start_line: usize,
    pub start_col: usize,
    pub end_line: usize,
    pub end_col: usize,
}

impl Span {
    pub fn new(start_line: usize, start_col: usize, end_line: usize, end_col: usize) -> Self {
        Self { start_line, start_col, end_line, end_col }
    }

    pub fn dummy() -> Self {
        Self { start_line: 0, start_col: 0, end_line: 0, end_col: 0 }
    }
}

#[derive(Debug, Clone)]
pub enum Stmt {
    FunctionDef {
        name: String,
        params: Vec<Param>,
        return_type: Option<Type>,
        body: Block,
        span: Span,
    },
    Assignment {
        target: Pattern,
        value: Expr,
        explicit_type: Option<Type>,
        is_mut: bool,
        span: Span,
    },
    ExprStmt {
        expr: Expr,
        span: Span,
    },
    If {
        condition: Expr,
        then_block: Block,
        else_block: Option<Block>,
        span: Span,
    },
    While {
        condition: Expr,
        body: Block,
        span: Span,
    },
    For {
        variable: String,
        iterable: Expr,
        body: Block,
        span: Span,
    },
    Return {
        value: Option<Expr>,
        span: Span,
    },
    Pass,
}

#[derive(Debug, Clone)]
pub struct Param {
    pub name: String,
    pub type_annotation: Option<Type>,
    pub span: Span,
}

#[derive(Debug, Clone)]
pub enum Pattern {
    Ident(String),
    // Extensible: Tuple, etc.
}

#[derive(Debug, Clone)]
pub enum Expr {
    BinaryOp {
        left: Box<Expr>,
        op: BinOp,
        right: Box<Expr>,
        span: Span,
    },
    UnaryOp {
        op: UnOp,
        expr: Box<Expr>,
        span: Span,
    },
    Call {
        function: Box<Expr>,
        args: Vec<Expr>,
        span: Span,
    },
    Index {
        target: Box<Expr>,
        index: Box<Expr>,
        span: Span,
    },
    Literal(Lit),
    Identifier(String, Span),
    RegionBlock {
        body: Block,
        span: Span,
    },
    Grouping {
        expr: Box<Expr>,
        span: Span,
    },
}

#[derive(Debug, Clone)]
pub enum Lit {
    Int(i64, Span),
    Float(f64, Span),
    Bool(bool, Span),
    String(String, Span),
    None(Span),
    List(Vec<Expr>, Span),
}

#[derive(Debug, Clone, PartialEq)]
pub enum BinOp {
    Add,
    Sub,
    Mul,
    Div,
    Mod,
    Eq,
    Ne,
    Lt,
    Gt,
    Le,
    Ge,
    And,
    Or,
}

#[derive(Debug, Clone, PartialEq)]
pub enum UnOp {
    Neg,
    Not,
}

#[derive(Debug, Clone, PartialEq)]
pub enum Type {
    Primitive(PrimType),
    List(Box<Type>),
    Dict(Box<Type>, Box<Type>),
    Function { params: Vec<Type>, ret: Box<Type> },
    Custom(String),
    Inferred,
}

#[derive(Debug, Clone, PartialEq)]
pub enum PrimType {
    Int,
    Float,
    Bool,
    Str,
    NoneType,
}
```

**Verification:**
```bash
cd snap-compiler && cargo build
```

---

### Chunk 4: Parser — "First Light" Milestone

**Goal:** Implement a recursive-descent parser that converts a `Vec<Token>` into an AST and can print it back. This is the **First Light** milestone: the compiler can read source, lex it, parse it, and dump the AST to stdout.

**Depends on:** Chunks 2 + 3

**File: `src/parser/mod.rs`**:
```rust
pub mod ast;

use crate::error::{SnapError, SnapResult};
use crate::lexer::{Token, TokenKind};
use ast::*;

pub struct Parser {
    tokens: Vec<Token>,
    pos: usize,
}

impl Parser {
    pub fn new(tokens: Vec<Token>) -> Self {
        Self { tokens, pos: 0 }
    }

    fn peek(&self) -> Option<&Token> {
        self.tokens.get(self.pos)
    }

    fn peek_kind(&self) -> Option<TokenKind> {
        self.peek().map(|t| t.kind.clone())
    }

    fn advance(&mut self) -> Option<&Token> {
        let tok = self.tokens.get(self.pos);
        self.pos += 1;
        tok
    }

    fn previous(&self) -> Option<&Token> {
        if self.pos > 0 {
            self.tokens.get(self.pos - 1)
        } else {
            None
        }
    }

    fn check(&self, kind: &TokenKind) -> bool {
        self.peek_kind().as_ref().map_or(false, |k| k == kind)
    }

    fn expect(&mut self, kind: &TokenKind, msg: &str) -> SnapResult<()> {
        if self.check(kind) {
            self.advance();
            Ok(())
        } else {
            let tok = self.peek().cloned().unwrap_or_else(|| {
                Token::new(TokenKind::EOF, String::new(), 0, 0)
            });
            Err(SnapError::Parse {
                message: format!("{}: expected {:?}, got {:?}", msg, kind, tok.kind),
                line: tok.line,
                col: tok.column,
            })
        }
    }

    fn span_from(&self, start: &Token, end: &Token) -> Span {
        Span::new(start.line, start.column, end.line, end.column)
    }

    // ---------- Public API ----------

    pub fn parse(&mut self) -> SnapResult<Module> {
        let start_tok = self.peek().cloned().unwrap_or_else(|| {
            Token::new(TokenKind::EOF, String::new(), 1, 1)
        });
        let mut stmts = Vec::new();
        while !self.check(&TokenKind::EOF) {
            stmts.push(self.parse_stmt()?);
        }
        let end_tok = self.previous().cloned().unwrap_or_else(|| start_tok.clone());
        Ok(Module {
            stmts,
            span: self.span_from(&start_tok, &end_tok),
        })
    }

    // ---------- Statement parsing ----------

    fn parse_stmt(&mut self) -> SnapResult<Stmt> {
        // Skip standalone newlines
        while self.check(&TokenKind::Newline) {
            self.advance();
        }
        if self.check(&TokenKind::EOF) {
            return Err(SnapError::Parse {
                message: "Unexpected EOF".into(),
                line: 0,
                col: 0,
            });
        }

        match self.peek_kind() {
            Some(TokenKind::Def) => self.parse_function_def(),
            Some(TokenKind::If) => self.parse_if(),
            Some(TokenKind::While) => self.parse_while(),
            Some(TokenKind::For) => self.parse_for(),
            Some(TokenKind::Return) => self.parse_return(),
            Some(TokenKind::Let) => self.parse_let(),
            Some(TokenKind::Pass) => {
                self.advance();
                Ok(Stmt::Pass)
            }
            _ => {
                // Expression statement
                let expr = self.parse_expr()?;
                let span = expr.span();
                Ok(Stmt::ExprStmt { expr, span })
            }
        }
    }

    fn parse_function_def(&mut self) -> SnapResult<Stmt> {
        let start = self.advance().unwrap().clone(); // 'def'
        let name = self.expect_identifier("Expected function name")?;
        self.expect(&TokenKind::LParen, "Expected '(' after function name")?;
        let mut params = Vec::new();
        while !self.check(&TokenKind::RParen) {
            let param_start = self.peek().cloned().unwrap();
            let param_name = self.expect_identifier("Expected parameter name")?;
            let type_ann = if self.check(&TokenKind::Colon) {
                self.advance();
                Some(self.parse_type()?)
            } else {
                None
            };
            let param_end = self.previous().cloned().unwrap();
            params.push(Param {
                name: param_name,
                type_annotation: type_ann,
                span: self.span_from(&param_start, &param_end),
            });
            if self.check(&TokenKind::Comma) {
                self.advance();
            }
        }
        self.advance(); // RParen
        let return_type = if self.check(&TokenKind::Arrow) {
            self.advance();
            Some(self.parse_type()?)
        } else {
            None
        };
        self.expect(&TokenKind::Colon, "Expected ':' after function signature")?;
        let body = self.parse_block()?;
        let end = self.previous().cloned().unwrap_or_else(|| start.clone());
        Ok(Stmt::FunctionDef {
            name,
            params,
            return_type,
            body,
            span: self.span_from(&start, &end),
        })
    }

    fn parse_if(&mut self) -> SnapResult<Stmt> {
        let start = self.advance().unwrap().clone(); // 'if'
        let condition = self.parse_expr()?;
        self.expect(&TokenKind::Colon, "Expected ':' after if condition")?;
        let then_block = self.parse_block()?;
        let else_block = if self.check(&TokenKind::Elif) || self.check(&TokenKind::Else) {
            // For simplicity, treat elif as nested if in else
            Some(self.parse_block()?) // Simplified: just parse the else block
        } else {
            None
        };
        let end = self.previous().cloned().unwrap_or(start.clone());
        Ok(Stmt::If {
            condition,
            then_block,
            else_block,
            span: self.span_from(&start, &end),
        })
    }

    fn parse_while(&mut self) -> SnapResult<Stmt> {
        let start = self.advance().unwrap().clone();
        let condition = self.parse_expr()?;
        self.expect(&TokenKind::Colon, "Expected ':' after while condition")?;
        let body = self.parse_block()?;
        let end = self.previous().cloned().unwrap_or(start.clone());
        Ok(Stmt::While { condition, body, span: self.span_from(&start, &end) })
    }

    fn parse_for(&mut self) -> SnapResult<Stmt> {
        let start = self.advance().unwrap().clone();
        let variable = self.expect_identifier("Expected loop variable")?;
        self.expect(&TokenKind::In, "Expected 'in' after for variable")?;
        let iterable = self.parse_expr()?;
        self.expect(&TokenKind::Colon, "Expected ':' after for expression")?;
        let body = self.parse_block()?;
        let end = self.previous().cloned().unwrap_or(start.clone());
        Ok(Stmt::For { variable, iterable, body, span: self.span_from(&start, &end) })
    }

    fn parse_return(&mut self) -> SnapResult<Stmt> {
        let start = self.advance().unwrap().clone();
        let value = if self.check(&TokenKind::Newline) || self.check(&TokenKind::EOF) {
            None
        } else {
            Some(self.parse_expr()?)
        };
        let end = self.previous().cloned().unwrap_or(start.clone());
        Ok(Stmt::Return { value, span: self.span_from(&start, &end) })
    }

    fn parse_let(&mut self) -> SnapResult<Stmt> {
        let start = self.advance().unwrap().clone(); // 'let'
        let is_mut = self.check(&TokenKind::Mut);
        if is_mut {
            self.advance();
        }
        let name = self.expect_identifier("Expected variable name")?;
        let explicit_type = if self.check(&TokenKind::Colon) {
            self.advance();
            Some(self.parse_type()?)
        } else {
            None
        };
        self.expect(&TokenKind::Eq, "Expected '=' in let assignment")?;
        let value = self.parse_expr()?;
        let end = self.previous().cloned().unwrap_or(start.clone());
        Ok(Stmt::Assignment {
            target: Pattern::Ident(name),
            value,
            explicit_type,
            is_mut,
            span: self.span_from(&start, &end),
        })
    }

    // ---------- Expression parsing (Pratt / precedence climbing) ----------

    fn parse_expr(&mut self) -> SnapResult<Expr> {
        self.parse_or()
    }

    fn parse_or(&mut self) -> SnapResult<Expr> {
        let mut left = self.parse_and()?;
        while self.check(&TokenKind::Or) {
            let op_tok = self.advance().unwrap().clone();
            let right = self.parse_and()?;
            left = Expr::BinaryOp {
                left: Box::new(left),
                op: BinOp::Or,
                right: Box::new(right),
                span: Span::dummy(), // TODO: merge spans
            };
        }
        Ok(left)
    }

    fn parse_and(&mut self) -> SnapResult<Expr> {
        let mut left = self.parse_equality()?;
        while self.check(&TokenKind::And) {
            self.advance();
            let right = self.parse_equality()?;
            left = Expr::BinaryOp {
                left: Box::new(left),
                op: BinOp::And,
                right: Box::new(right),
                span: Span::dummy(),
            };
        }
        Ok(left)
    }

    fn parse_equality(&mut self) -> SnapResult<Expr> {
        let mut left = self.parse_comparison()?;
        while self.check(&TokenKind::EqEq) || self.check(&TokenKind::BangEq) {
            let op = if self.check(&TokenKind::EqEq) { BinOp::Eq } else { BinOp::Ne };
            self.advance();
            let right = self.parse_comparison()?;
            left = Expr::BinaryOp {
                left: Box::new(left),
                op,
                right: Box::new(right),
                span: Span::dummy(),
            };
        }
        Ok(left)
    }

    fn parse_comparison(&mut self) -> SnapResult<Expr> {
        let mut left = self.parse_term()?;
        while self.check(&TokenKind::Lt) || self.check(&TokenKind::Gt)
            || self.check(&TokenKind::LtEq) || self.check(&TokenKind::GtEq)
        {
            let op = match self.peek_kind() {
                Some(TokenKind::Lt) => BinOp::Lt,
                Some(TokenKind::Gt) => BinOp::Gt,
                Some(TokenKind::LtEq) => BinOp::Le,
                Some(TokenKind::GtEq) => BinOp::Ge,
                _ => unreachable!(),
            };
            self.advance();
            let right = self.parse_term()?;
            left = Expr::BinaryOp {
                left: Box::new(left),
                op,
                right: Box::new(right),
                span: Span::dummy(),
            };
        }
        Ok(left)
    }

    fn parse_term(&mut self) -> SnapResult<Expr> {
        let mut left = self.parse_factor()?;
        while self.check(&TokenKind::Plus) || self.check(&TokenKind::Minus) {
            let op = if self.check(&TokenKind::Plus) { BinOp::Add } else { BinOp::Sub };
            self.advance();
            let right = self.parse_factor()?;
            left = Expr::BinaryOp {
                left: Box::new(left),
                op,
                right: Box::new(right),
                span: Span::dummy(),
            };
        }
        Ok(left)
    }

    fn parse_factor(&mut self) -> SnapResult<Expr> {
        let mut left = self.parse_unary()?;
        while self.check(&TokenKind::Star) || self.check(&TokenKind::Slash) || self.check(&TokenKind::Percent) {
            let op = if self.check(&TokenKind::Star) { BinOp::Mul }
                else if self.check(&TokenKind::Slash) { BinOp::Div }
                else { BinOp::Mod };
            self.advance();
            let right = self.parse_unary()?;
            left = Expr::BinaryOp {
                left: Box::new(left),
                op,
                right: Box::new(right),
                span: Span::dummy(),
            };
        }
        Ok(left)
    }

    fn parse_unary(&mut self) -> SnapResult<Expr> {
        if self.check(&TokenKind::Minus) || self.check(&TokenKind::Bang) || self.check(&TokenKind::Not) {
            let op = if self.check(&TokenKind::Minus) || self.check(&TokenKind::Bang) {
                UnOp::Neg
            } else {
                UnOp::Not
            };
            self.advance();
            let expr = self.parse_unary()?;
            return Ok(Expr::UnaryOp {
                op,
                expr: Box::new(expr),
                span: Span::dummy(),
            });
        }
        self.parse_call()
    }

    fn parse_call(&mut self) -> SnapResult<Expr> {
        let mut expr = self.parse_primary()?;
        loop {
            if self.check(&TokenKind::LParen) {
                self.advance();
                let mut args = Vec::new();
                while !self.check(&TokenKind::RParen) {
                    args.push(self.parse_expr()?);
                    if self.check(&TokenKind::Comma) {
                        self.advance();
                    }
                }
                self.advance(); // RParen
                expr = Expr::Call {
                    function: Box::new(expr),
                    args,
                    span: Span::dummy(),
                };
            } else if self.check(&TokenKind::LBracket) {
                self.advance();
                let index = self.parse_expr()?;
                self.expect(&TokenKind::RBracket, "Expected ']' after index")?;
                expr = Expr::Index {
                    target: Box::new(expr),
                    index: Box::new(index),
                    span: Span::dummy(),
                };
            } else {
                break;
            }
        }
        Ok(expr)
    }

    fn parse_primary(&mut self) -> SnapResult<Expr> {
        match self.peek_kind() {
            Some(TokenKind::IntLiteral(val)) => {
                let tok = self.advance().unwrap().clone();
                Ok(Expr::Literal(Lit::Int(val, Span::new(tok.line, tok.column, tok.line, tok.column))))
            }
            Some(TokenKind::FloatLiteral(val)) => {
                let tok = self.advance().unwrap().clone();
                Ok(Expr::Literal(Lit::Float(val, Span::new(tok.line, tok.column, tok.line, tok.column))))
            }
            Some(TokenKind::BoolLiteral(val)) => {
                let tok = self.advance().unwrap().clone();
                Ok(Expr::Literal(Lit::Bool(val, Span::new(tok.line, tok.column, tok.line, tok.column))))
            }
            Some(TokenKind::StringLiteral(val)) => {
                let tok = self.advance().unwrap().clone();
                Ok(Expr::Literal(Lit::String(val, Span::new(tok.line, tok.column, tok.line, tok.column))))
            }
            Some(TokenKind::None) => {
                let tok = self.advance().unwrap().clone();
                Ok(Expr::Literal(Lit::None(Span::new(tok.line, tok.column, tok.line, tok.column))))
            }
            Some(TokenKind::Identifier(name)) => {
                let tok = self.advance().unwrap().clone();
                Ok(Expr::Identifier(name.clone(), Span::new(tok.line, tok.column, tok.line, tok.column)))
            }
            Some(TokenKind::LParen) => {
                self.advance();
                let expr = self.parse_expr()?;
                self.expect(&TokenKind::RParen, "Expected ')' after grouped expression")?;
                Ok(Expr::Grouping { expr: Box::new(expr), span: Span::dummy() })
            }
            Some(TokenKind::LBracket) => {
                let tok = self.advance().unwrap().clone();
                let mut elems = Vec::new();
                while !self.check(&TokenKind::RBracket) {
                    elems.push(self.parse_expr()?);
                    if self.check(&TokenKind::Comma) {
                        self.advance();
                    }
                }
                self.advance();
                Ok(Expr::Literal(Lit::List(elems, Span::new(tok.line, tok.column, tok.line, tok.column))))
            }
            Some(TokenKind::Region) => {
                let start = self.advance().unwrap().clone();
                self.expect(&TokenKind::Colon, "Expected ':' after region")?;
                let body = self.parse_block()?;
                let end = self.previous().cloned().unwrap_or(start.clone());
                Ok(Expr::RegionBlock { body, span: self.span_from(&start, &end) })
            }
            _ => {
                let tok = self.peek().cloned().unwrap_or_else(|| {
                    Token::new(TokenKind::EOF, String::new(), 0, 0)
                });
                Err(SnapError::Parse {
                    message: format!("Unexpected token: {:?}", tok.kind),
                    line: tok.line,
                    col: tok.column,
                })
            }
        }
    }

    // ---------- Helpers ----------

    fn expect_identifier(&mut self, msg: &str) -> SnapResult<String> {
        if let Some(TokenKind::Identifier(name)) = self.peek_kind() {
            self.advance();
            Ok(name)
        } else {
            let tok = self.peek().cloned().unwrap();
            Err(SnapError::Parse {
                message: format!("{}: got {:?}", msg, tok.kind),
                line: tok.line,
                col: tok.column,
            })
        }
    }

    fn parse_type(&mut self) -> SnapResult<Type> {
        match self.peek_kind() {
            Some(TokenKind::Identifier(ref name)) => {
                let name = name.clone();
                self.advance();
                match name.as_str() {
                    "int" => Ok(Type::Primitive(PrimType::Int)),
                    "float" => Ok(Type::Primitive(PrimType::Float)),
                    "bool" => Ok(Type::Primitive(PrimType::Bool)),
                    "str" => Ok(Type::Primitive(PrimType::Str)),
                    _ => {
                        // Check for generic type like list[int]
                        if self.check(&TokenKind::LBracket) {
                            self.advance();
                            let inner = self.parse_type()?;
                            self.expect(&TokenKind::RBracket, "Expected ']' in generic type")?;
                            if name == "list" {
                                Ok(Type::List(Box::new(inner)))
                            } else if name == "dict" {
                                let second = self.parse_type()?;
                                Ok(Type::Dict(Box::new(inner), Box::new(second)))
                            } else {
                                Ok(Type::Custom(name))
                            }
                        } else {
                            Ok(Type::Custom(name))
                        }
                    }
                }
            }
            _ => {
                let tok = self.peek().cloned().unwrap();
                Err(SnapError::Parse {
                    message: format!("Expected type, got {:?}", tok.kind),
                    line: tok.line,
                    col: tok.column,
                })
            }
        }
    }

    fn parse_block(&mut self) -> SnapResult<Block> {
        let mut stmts = Vec::new();
        // Expect indented block
        if self.check(&TokenKind::Indent(0)) || matches!(self.peek_kind(), Some(TokenKind::Indent(_))) {
            self.advance(); // consume Indent
            while !self.check(&TokenKind::Dedent(0))
                && !self.check(&TokenKind::EOF)
                && !matches!(self.peek_kind(), Some(TokenKind::Dedent(_)))
            {
                // Skip blank lines
                while self.check(&TokenKind::Newline) {
                    self.advance();
                }
                if self.check(&TokenKind::Dedent(0)) || matches!(self.peek_kind(), Some(TokenKind::Dedent(_))) {
                    break;
                }
                stmts.push(self.parse_stmt()?);
            }
            // Consume dedent
            if matches!(self.peek_kind(), Some(TokenKind::Dedent(_))) {
                self.advance();
            }
        } else {
            // Single-line block after colon
            stmts.push(self.parse_stmt()?);
        }
        Ok(stmts)
    }
}
```

**File: `src/lib.rs`** — update to re-export properly:
```rust
pub mod error;
pub mod lexer;
pub mod parser;
pub mod semantic;
pub mod codegen;
pub mod optimizer;
```

**File: `src/main.rs`** — update to wire up the pipeline:
```rust
use clap::Parser;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;

#[derive(Parser)]
#[command(name = "snapc", version, about = "Snap language compiler")]
struct Cli {
    #[arg(short, long)]
    input: String,

    #[arg(long, default_value = "false")]
    print_ast: bool,

    #[arg(long, default_value = "false")]
    emit_llvm: bool,

    #[arg(short, long)]
    output: Option<String>,
}

fn main() -> anyhow::Result<()> {
    env_logger::init();
    let cli = Cli::parse();

    let source = std::fs::read_to_string(&cli.input)
        .map_err(|e| anyhow::anyhow!("Failed to read input file: {}", e))?;

    // Chunk 4 milestone: Lex -> Parse -> Print AST
    let lexer = Lexer::new(&source);
    let tokens = lexer.tokenize()
        .map_err(|e| anyhow::anyhow!("Lexer error: {}", e))?;

    let mut parser = Parser::new(tokens);
    let module = parser.parse()
        .map_err(|e| anyhow::anyhow!("Parser error: {}", e))?;

    if cli.print_ast {
        println!("{:#?}", module);
    }

    Ok(())
}
```

**First Light verification:**
```bash
cd snap-compiler

# Create a sample Snap file
cat > test_input.snap << 'EOF'
def greet(name):
    let msg = "Hello, " + name
    return msg

let x = 42
let y = x + 10

if y > 50:
    print("large")
else:
    print("small")
EOF

# Run the compiler with --print-ast
cargo run -- --input test_input.snap --print-ast
```

Expected output: Pretty-printed AST tree showing the Module with all Stmts, Exprs, and nested blocks.

Add a first integration test in `tests/first_light.rs`:
```rust
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;

#[test]
fn test_parse_simple_let() {
    let source = "let x = 42";
    let tokens = Lexer::new(source).tokenize().unwrap();
    let mut parser = Parser::new(tokens);
    let module = parser.parse().unwrap();
    assert_eq!(module.stmts.len(), 1);
}

#[test]
fn test_parse_function_def() {
    let source = "def foo(x):\n    return x\n";
    let tokens = Lexer::new(source).tokenize().unwrap();
    let mut parser = Parser::new(tokens);
    let module = parser.parse().unwrap();
    assert_eq!(module.stmts.len(), 1);
}

#[test]
fn test_parse_arithmetic() {
    let source = "let x = (1 + 2) * 3";
    let tokens = Lexer::new(source).tokenize().unwrap();
    let mut parser = Parser::new(tokens);
    let module = parser.parse().unwrap();
    assert_eq!(module.stmts.len(), 1);
}
```
```bash
cd snap-compiler && cargo test
```

---

### Chunk 5: C Emitter — Type Mapping & Scaffold

**Goal:** Create the C emission backend: type mapping from Snap types to C types, and scaffold for `src/c_emit/`.

**Depends on:** Chunks 3 + 4

**Files to create:**

`snap-compiler/src/c_emit/mod.rs`:
```rust
pub mod emit_expr;
pub mod emit_stmt;
pub mod emit_type;
pub mod emit_program;
```

`snap-compiler/src/c_emit/emit_type.rs`:
```rust
use crate::parser::ast::{Type, PrimType};

/// Snap type -> C type string.
pub fn c_type(snap_type: &Type, type_name_hint: &str) -> String {
    match snap_type {
        Type::Primitive(p) => c_prim_type(p),
        Type::List(elem) => {
            let inner = c_type(elem, "elem");
            format!("snap_list_t({})", inner)
        }
        Type::Dict(k, v) => {
            let kt = c_type(k, "key");
            let vt = c_type(v, "val");
            format!("snap_dict_t({}, {})", kt, vt)
        }
        Type::Function { params, ret } => {
            let ret_c = c_type(ret, "ret");
            let param_strs: Vec<String> = params.iter().map(|p| c_type(p, "")).collect();
            format!("{}(*)({})", ret_c, param_strs.join(", "))
        }
        Type::Custom(name) => name.clone(),
        Type::Inferred => "int64_t".to_string(),
    }
}

fn c_prim_type(p: &PrimType) -> String {
    match p {
        PrimType::Int    => "int64_t".into(),
        PrimType::Float  => "double".into(),
        PrimType::Bool   => "bool".into(),
        PrimType::Str    => "snap_string_t".into(),
        PrimType::NoneType => "void".into(),
    }
}
```

`snap-compiler/src/c_emit/emit_expr.rs`:
```rust
use crate::parser::ast::*;

/// Emit a C expression string from a Snap Expr.
pub fn emit_expr(expr: &Expr, indent: u32) -> String {
    match expr {
        Expr::Literal(lit) => emit_literal(lit),
        Expr::Identifier(name, _) => name.clone(),
        Expr::BinaryOp { left, op, right, .. } => {
            let l = emit_expr(left, indent);
            let r = emit_expr(right, indent);
            let c_op = match op {
                BinOp::Add => "+", BinOp::Sub => "-",
                BinOp::Mul => "*", BinOp::Div => "/",
                BinOp::Mod => "%",
                BinOp::Eq => "==", BinOp::Ne => "!=",
                BinOp::Lt => "<",  BinOp::Gt => ">",
                BinOp::Le => "<=", BinOp::Ge => ">=",
                BinOp::And => "&&", BinOp::Or => "||",
            };
            format!("({} {} {})", l, c_op, r)
        }
        Expr::UnaryOp { op, expr, .. } => {
            let inner = emit_expr(expr, indent);
            match op {
                UnOp::Neg => format!("(-{})", inner),
                UnOp::Not => format!("(!{})", inner),
            }
        }
        Expr::Call { function, args, .. } => {
            let fn_name = match function.as_ref() {
                Expr::Identifier(name, _) => name.clone(),
                other => emit_expr(other, indent),
            };
            let arg_strs: Vec<String> = args.iter().map(|a| emit_expr(a, indent)).collect();
            format!("{}({})", fn_name, arg_strs.join(", "))
        }
        Expr::Index { target, index, .. } => {
            let t = emit_expr(target, indent);
            let i = emit_expr(index, indent);
            format!("{}[{}]", t, i)
        }
        Expr::Grouping { expr, .. } => {
            format!("({})", emit_expr(expr, indent))
        }
        Expr::RegionBlock { body, .. } => {
            let mut out = String::from("{\n");
            for s in body {
                out.push_str(&format!("{}", crate::c_emit::emit_stmt::emit_stmt(s, indent + 1)));
            }
            out.push_str(&format!("{}", "}\n"));
            out
        }
    }
}

fn emit_literal(lit: &Lit) -> String {
    match lit {
        Lit::Int(val, _) => format!("{}", val),
        Lit::Float(val, _) => format!("{}", val),
        Lit::Bool(val, _) => if *val { "true".into() } else { "false".into() },
        Lit::String(val, _) => format!("\"{}\"", val.replace('\\', "\\\\").replace('"', "\\\"")),
        Lit::None(_) => "0".into(),
        Lit::List(elems, _) => {
            let elem_strs: Vec<String> = elems.iter().map(|e| emit_expr(e, 0)).collect();
            format!("{{ {} }}", elem_strs.join(", "))
        }
    }
}
```

`snap-compiler/src/c_emit/emit_stmt.rs`:
```rust
use crate::parser::ast::*;
use super::emit_expr::emit_expr;

/// Emit a C statement string from a Snap Stmt.
pub fn emit_stmt(stmt: &Stmt, indent: u32) -> String {
    let pad = "    ".repeat(indent as usize);
    match stmt {
        Stmt::Assignment { target, value, explicit_type, .. } => {
            let name = match target { Pattern::Ident(n) => n.clone() };
            let type_str = match explicit_type {
                Some(t) => super::emit_type::c_type(t, &name) + " ",
                None => String::new(),
            };
            let val = emit_expr(value, indent);
            format!("{}{}{} = {};\n", pad, type_str, name, val)
        }
        Stmt::ExprStmt { expr, .. } => {
            format!("{}{};\n", pad, emit_expr(expr, indent))
        }
        Stmt::Return { value, .. } => {
            match value {
                Some(expr) => format!("{}return {};\n", pad, emit_expr(expr, indent)),
                None => format!("{}return;\n", pad),
            }
        }
        Stmt::If { condition, then_block, else_block, .. } => {
            let mut out = format!("{}if ({}) {{\n", pad, emit_expr(condition, indent));
            for s in then_block {
                out.push_str(&emit_stmt(s, indent + 1));
            }
            if let Some(eb) = else_block {
                out.push_str(&format!("{}}} else {{\n", pad));
                for s in eb {
                    out.push_str(&emit_stmt(s, indent + 1));
                }
            }
            out.push_str(&format!("{}}}\n", pad));
            out
        }
        Stmt::While { condition, body, .. } => {
            let mut out = format!("{}while ({}) {{\n", pad, emit_expr(condition, indent));
            for s in body {
                out.push_str(&emit_stmt(s, indent + 1));
            }
            out.push_str(&format!("{}}}\n", pad));
            out
        }
        Stmt::For { variable, iterable, body, .. } => {
            // For loop: for i in range-like or list
            let it = emit_expr(iterable, indent);
            let mut out = format!("{{ /* for {} in {} */\n", variable, it);
            out.push_str(&format!("{}size_t __i_##{} = 0;\n", pad, variable));
            out.push_str(&format!("{}while (__i_{} < ({}).len) {{\n", pad, variable, it));
            out.push_str(&format!("{}{} {} = ({}).ptr[__i_{}];\n",
                pad, "    ", variable, it, variable));
            for s in body {
                out.push_str(&emit_stmt(s, indent + 2));
            }
            out.push_str(&format!("{}}} __i_{}++;\n", pad, variable));
            out.push_str(&format!("{}}}\n", pad));
            out
        }
        Stmt::FunctionDef { name, params, return_type, body, .. } => {
            let ret = match return_type {
                Some(t) => super::emit_type::c_type(t, name),
                None => "void".into(),
            };
            let param_strs: Vec<String> = params.iter()
                .map(|p| {
                    let t = p.type_annotation.as_ref()
                        .map(|ta| super::emit_type::c_type(ta, &p.name))
                        .unwrap_or_else(|| "int64_t".into());
                    format!("{} {}", t, p.name)
                })
                .collect();
            let mut out = format!("{}{}({}) {{\n", pad, ret, param_strs.join(", "));
            for s in body {
                out.push_str(&emit_stmt(s, indent + 1));
            }
            out.push_str(&format!("{}}}\n", pad));
            out
        }
        Stmt::Pass => format!("{}/* pass */\n", pad),
    }
}
```

`snap-compiler/src/c_emit/emit_program.rs`:
```rust
use crate::parser::ast::*;
use super::emit_stmt::emit_stmt;

/// Top-level orchestrator: Module -> .c file string.
pub fn emit_program(module: &Module) -> String {
    let mut out = String::new();

    // Standard headers
    out.push_str("/* Generated by snapc — Snap Compiler */\n");
    out.push_str("#include <stdint.h>\n");
    out.push_str("#include <stdbool.h>\n");
    out.push_str("#include <stddef.h>\n");
    out.push_str("#include <stdlib.h>\n");
    out.push_str("#include <string.h>\n\n");

    // ARC helper structs and functions
    out.push_str("// --- ARC types ---\n");
    out.push_str("typedef struct { char *ptr; size_t len; volatile int rc; } snap_string_t;\n");
    out.push_str("#define snap_list_t(T) struct { T *ptr; size_t len; size_t cap; volatile int rc; }\n\n");

    out.push_str("static inline void snap_retain(volatile int *rc) {\n");
    out.push_str("    if (rc) __sync_fetch_and_add(rc, 1);\n");
    out.push_str("}\n");
    out.push_str("static inline void snap_release(volatile int *rc, void *ptr) {\n");
    out.push_str("    if (rc && __sync_sub_and_fetch(rc, 1) == 0) { free(ptr); }\n");
    out.push_str("}\n\n");

    // Emit all statements
    for stmt in &module.stmts {
        out.push_str(&emit_stmt(stmt, 0));
    }

    out
}
```

`snap-compiler/src/lib.rs` — add `c_emit` module:
```rust
pub mod error;
pub mod lexer;
pub mod parser;
pub mod semantic;
pub mod c_emit;
// codegen is feature-gated — see Cargo.toml
#[cfg(feature = "llvm-backend")]
pub mod codegen;
#[cfg(feature = "llvm-backend")]
pub mod optimizer;
```

**Verification:**
```bash
cd snap-compiler && cargo build
```

---

### Chunk 6: C Transpilation — "Hello World" Milestone

**Goal:** The compiler can emit a valid `.c` file from a Snap AST, and the C file compiles with `gcc -O3`.

**Depends on:** Chunks 4 + 5

**File: `src/main.rs`** — update to support `--emit-c` and wire up C emitter:
```rust
use clap::Parser;
use snap_compiler::c_emit::emit_program::emit_program;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;

#[derive(Parser)]
#[command(name = "snapc", version, about = "Snap language compiler")]
struct Cli {
    #[arg(short, long)]
    input: String,

    #[arg(short, long)]
    output: Option<String>,

    /// Emit C source (default, no flag needed)
    #[arg(long, default_value = "false")]
    emit_c: bool,

    /// Emit LLVM IR (requires llvm-backend feature)
    #[arg(long, default_value = "false")]
    emit_llvm: bool,

    #[arg(long, default_value = "false")]
    print_ast: bool,
}

fn main() -> anyhow::Result<()> {
    env_logger::init();
    let cli = Cli::parse();

    let source = std::fs::read_to_string(&cli.input)
        .map_err(|e| anyhow::anyhow!("Failed to read input file: {}", e))?;

    // Lex
    let lexer = Lexer::new(&source);
    let tokens = lexer.tokenize()?;

    // Parse
    let mut parser = Parser::new(tokens);
    let module = parser.parse()?;

    if cli.print_ast {
        println!("{:#?}", module);
    }

    // Default: emit C
    if !cli.emit_llvm {
        let c_source = emit_program(&module);
        let output_path = cli.output.unwrap_or_else(|| "output.c".to_string());
        std::fs::write(&output_path, &c_source)?;
        eprintln!("Written C source to {}", output_path);

        // Optionally compile with gcc if requested
        if cli.emit_c {
            let bin_path = output_path.replace(".c", "");
            let status = std::process::Command::new("gcc")
                .args(["-O3", "-o", &bin_path, &output_path])
                .status()?;
            if status.success() {
                eprintln!("Compiled to binary: {}", bin_path);
            }
        }
    }

    Ok(())
}
```

**Hello World verification (C transpilation):**
```bash
cd snap-compiler

# Create a Snap program
cat > hello.snap << 'EOF'
def main():
    let x = 5
    let y = x + 3
    return y
EOF

# Emit C source
cargo run -- --input hello.snap -o hello.c

# Verify the .c file was generated
cat hello.c

# Compile with gcc -O3
gcc -O3 -o hello hello.c

# Run it
./hello
echo $?   # should print 8
```

Add `tests/hello_world_c.rs`:
```rust
use snap_compiler::c_emit::emit_program::emit_program;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;

fn compile_to_c(source: &str) -> String {
    let tokens = Lexer::new(source).tokenize().unwrap();
    let mut parser = Parser::new(tokens);
    let module = parser.parse().unwrap();
    emit_program(&module)
}

#[test]
fn test_c_emit_int_literal() {
    let c = compile_to_c("let x = 42");
    assert!(c.contains("42"), "C output should contain the integer literal");
}

#[test]
fn test_c_emit_function() {
    let source = "def foo():\n    return 1\n";
    let c = compile_to_c(source);
    assert!(c.contains("int64_t foo("), "C output should contain function definition");
}

#[test]
fn test_c_emit_addition() {
    let c = compile_to_c("let x = 2 + 3");
    assert!(c.contains("(2 + 3)"), "C output should contain addition");
}
```
```bash
cd snap-compiler && cargo test --test hello_world_c
```

---

### Chunk 7: Symbol Table & Type Environment

**Goal:** Implement the scoped type environment that will be used by the semantic analysis passes (GTI and borrow checker).

**Depends on:** Chunks 3 + 4

**File: `src/semantic/symbol_table.rs`**:
```rust
use crate::parser::ast::{Type, Span};
use std::collections::HashMap;

#[derive(Debug, Clone, PartialEq)]
pub enum OwnershipState {
    Owned,
    Borrowed,
    Moved,
}

#[derive(Debug, Clone, PartialEq)]
pub enum StorageClass {
    Stack,
    Heap,
    RegionArena(String), // named region label
}

#[derive(Debug, Clone)]
pub struct Symbol {
    pub name: String,
    pub resolved_type: Type,
    pub ownership: OwnershipState,
    pub lifetime: usize,       // unique region ID
    pub storage: StorageClass,
    pub is_mut: bool,
    pub defined_at: Span,
}

/// A scoped type environment with ownership tracking.
#[derive(Debug)]
pub struct ScopedSymbolTable {
    /// Stack of scopes. Index 0 = global scope.
    pub scopes: Vec<HashMap<String, Symbol>>,
    /// Current lifetime counter (incremented for each new allocation).
    pub lifetime_counter: usize,
}

impl ScopedSymbolTable {
    pub fn new() -> Self {
        Self {
            scopes: vec![HashMap::new()],
            lifetime_counter: 0,
        }
    }

    /// Enter a new nested scope.
    pub fn enter_scope(&mut self) {
        self.scopes.push(HashMap::new());
    }

    /// Exit the current scope, returning any symbols defined in it.
    pub fn exit_scope(&mut self) -> HashMap<String, Symbol> {
        self.scopes.pop().unwrap_or_default()
    }

    /// Insert a symbol into the current (innermost) scope.
    pub fn insert(&mut self, name: &str, resolved_type: Type, is_mut: bool, span: Span) {
        let lifetime = self.lifetime_counter;
        self.lifetime_counter += 1;
        let entry = self.scopes.last_mut().unwrap();
        entry.insert(name.to_string(), Symbol {
            name: name.to_string(),
            resolved_type,
            ownership: OwnershipState::Owned,
            lifetime,
            storage: StorageClass::Stack,
            is_mut,
            defined_at: span,
        });
    }

    /// Look up a symbol by name across all scopes (innermost first).
    pub fn lookup(&self, name: &str) -> Option<&Symbol> {
        for scope in self.scopes.iter().rev() {
            if let Some(sym) = scope.get(name) {
                return Some(sym);
            }
        }
        None
    }

    /// Look up a symbol mutably (for updating ownership state).
    pub fn lookup_mut(&mut self, name: &str) -> Option<&mut Symbol> {
        for scope in self.scopes.iter_mut().rev() {
            if let Some(sym) = scope.get_mut(name) {
                return Some(sym);
            }
        }
        None
    }

    /// Set ownership state of a variable.
    pub fn set_ownership(&mut self, name: &str, state: OwnershipState) -> bool {
        self.lookup_mut(name).map(|s| {
            s.ownership = state;
        }).is_some()
    }

    /// Check if current scope is the global scope.
    pub fn is_global_scope(&self) -> bool {
        self.scopes.len() == 1
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_scope_push_pop() {
        let mut table = ScopedSymbolTable::new();
        table.insert("x", Type::Primitive(crate::parser::ast::PrimType::Int), false, Span::dummy());
        assert!(table.lookup("x").is_some());

        table.enter_scope();
        table.insert("y", Type::Primitive(crate::parser::ast::PrimType::Float), false, Span::dummy());
        assert!(table.lookup("x").is_some());
        assert!(table.lookup("y").is_some());

        table.exit_scope();
        assert!(table.lookup("x").is_some());
        assert!(table.lookup("y").is_none());
    }

    #[test]
    fn test_ownership_tracking() {
        let mut table = ScopedSymbolTable::new();
        table.insert("v", Type::Primitive(crate::parser::ast::PrimType::Int), true, Span::dummy());
        assert_eq!(table.lookup("v").unwrap().ownership, OwnershipState::Owned);

        table.set_ownership("v", OwnershipState::Moved);
        assert_eq!(table.lookup("v").unwrap().ownership, OwnershipState::Moved);
    }
}
```

**Verification:**
```bash
cd snap-compiler && cargo test
```

---

### Chunk 8: Global Type Inference (GTI)

**Goal:** Implement a Hindley-Milner type inference engine that infers types for all expressions without explicit annotations.

**Depends on:** Chunks 4 + 7

**File: `src/semantic/gti.rs`**:
```rust
use crate::error::{SnapError, SnapResult};
use crate::parser::ast::*;
use crate::semantic::symbol_table::ScopedSymbolTable;
use std::collections::HashMap;

/// A type variable used during unification.
#[derive(Debug, Clone, PartialEq)]
pub enum TypeVar {
    Unbound(u64),
    Link(Box<TypeVar>),
    Generic(Type),
    Rigid(Type), // concrete, non-unifiable
}

/// Constraint between two type expressions.
#[derive(Debug, Clone)]
pub struct Constraint {
    pub left: TypeVar,
    pub right: TypeVar,
    pub span: Span,
}

pub struct TypeInferer {
    pub var_count: u64,
    pub substitutions: HashMap<u64, TypeVar>,
    pub constraints: Vec<Constraint>,
}

impl TypeInferer {
    pub fn new() -> Self {
        Self {
            var_count: 0,
            substitutions: HashMap::new(),
            constraints: Vec::new(),
        }
    }

    pub fn fresh_var(&mut self) -> TypeVar {
        let id = self.var_count;
        self.var_count += 1;
        TypeVar::Unbound(id)
    }

    // ---------- Type inference entry point ----------

    pub fn infer_module(
        &mut self,
        module: &Module,
        table: &mut ScopedSymbolTable,
    ) -> SnapResult<()> {
        for stmt in &module.stmts {
            self.infer_stmt(stmt, table)?;
        }
        self.unify_all()?;
        Ok(())
    }

    pub fn infer_stmt(
        &mut self,
        stmt: &Stmt,
        table: &mut ScopedSymbolTable,
    ) -> SnapResult<TypeVar> {
        match stmt {
            Stmt::Assignment { target, value, explicit_type, .. } => {
                let name = match target {
                    Pattern::Ident(n) => n.clone(),
                };
                let value_type = self.infer_expr(value, table)?;
                let resolved = self.resolve(&value_type);
                let resolved_type = match &resolved {
                    TypeVar::Generic(t) | TypeVar::Rigid(t) => t.clone(),
                    _ => Type::Inferred,
                };
                table.insert(
                    &name,
                    resolved_type,
                    false,
                    Span::dummy(),
                );
                Ok(value_type)
            }
            Stmt::ExprStmt { expr, .. } => self.infer_expr(expr, table),
            Stmt::Return { value, .. } => {
                if let Some(expr) = value {
                    self.infer_expr(expr, table)
                } else {
                    Ok(TypeVar::Rigid(Type::Primitive(PrimType::NoneType)))
                }
            }
            Stmt::FunctionDef { name, params, body, return_type, .. } => {
                // Infer parameter types
                for param in params {
                    let param_type = match &param.type_annotation {
                        Some(t) => TypeVar::Rigid(t.clone()),
                        None => self.fresh_var(),
                    };
                    table.insert(
                        &param.name,
                        param.type_annotation.clone().unwrap_or(Type::Inferred),
                        false,
                        Span::dummy(),
                    );
                }

                // Enter function scope
                table.enter_scope();
                for param in params {
                    let pt = param.type_annotation.clone().unwrap_or(Type::Inferred);
                    table.insert(&param.name, pt, false, Span::dummy());
                }

                let body_type = self.infer_block(body, table)?;

                let expected_ret = match return_type {
                    Some(t) => TypeVar::Rigid(t.clone()),
                    None => TypeVar::Rigid(Type::Primitive(PrimType::NoneType)),
                };

                // Constrain: body type = return type
                self.constraints.push(Constraint {
                    left: body_type,
                    right: expected_ret,
                    span: Span::dummy(),
                });

                table.exit_scope();
                Ok(TypeVar::Rigid(Type::Primitive(PrimType::NoneType)))
            }
            Stmt::If { condition, then_block, else_block, .. } => {
                self.infer_expr(condition, table)?;
                let then_type = self.infer_block(then_block, table)?;
                if let Some(eb) = else_block {
                    let else_type = self.infer_block(eb, table)?;
                    // Unify then and else types
                    self.constraints.push(Constraint {
                        left: then_type,
                        right: else_type,
                        span: Span::dummy(),
                    });
                }
                Ok(TypeVar::Rigid(Type::Primitive(PrimType::NoneType)))
            }
            _ => Ok(TypeVar::Rigid(Type::Primitive(PrimType::NoneType))),
        }
    }

    pub fn infer_block(
        &mut self,
        block: &Block,
        table: &mut ScopedSymbolTable,
    ) -> SnapResult<TypeVar> {
        let mut last_type = TypeVar::Rigid(Type::Primitive(PrimType::NoneType));
        for stmt in block {
            last_type = self.infer_stmt(stmt, table)?;
        }
        Ok(last_type)
    }

    pub fn infer_expr(
        &mut self,
        expr: &Expr,
        table: &mut ScopedSymbolTable,
    ) -> SnapResult<TypeVar> {
        match expr {
            Expr::Literal(lit) => Ok(match lit {
                Lit::Int(_, _) => TypeVar::Rigid(Type::Primitive(PrimType::Int)),
                Lit::Float(_, _) => TypeVar::Rigid(Type::Primitive(PrimType::Float)),
                Lit::Bool(_, _) => TypeVar::Rigid(Type::Primitive(PrimType::Bool)),
                Lit::String(_, _) => TypeVar::Rigid(Type::Primitive(PrimType::Str)),
                Lit::None(_) => TypeVar::Rigid(Type::Primitive(PrimType::NoneType)),
                Lit::List(_, _) => {
                    let elem_var = self.fresh_var();
                    TypeVar::Rigid(Type::List(Box::new(Type::Inferred)))
                }
            }),
            Expr::Identifier(name, _span) => {
                let sym = table.lookup(name).ok_or_else(|| {
                    SnapError::TypeError {
                        message: format!("Undefined variable: {}", name),
                        line: 0, col: 0,
                    }
                })?;
                Ok(TypeVar::Rigid(sym.resolved_type.clone()))
            }
            Expr::BinaryOp { left, right, .. } => {
                let l = self.infer_expr(left, table)?;
                let r = self.infer_expr(right, table)?;
                self.constraints.push(Constraint {
                    left: l.clone(),
                    right: r.clone(),
                    span: Span::dummy(),
                });
                // Result type same as operands
                Ok(l)
            }
            Expr::UnaryOp { expr, .. } => self.infer_expr(expr, table),
            Expr::Call { function, args, .. } => {
                let fn_type = self.infer_expr(function, table)?;
                for arg in args {
                    self.infer_expr(arg, table)?;
                }
                // Result type = return type of function
                let ret_var = self.fresh_var();
                Ok(ret_var)
            }
            _ => Ok(self.fresh_var()),
        }
    }

    // ---------- Unification ----------

    pub fn unify(&mut self, a: &TypeVar, b: &TypeVar) -> SnapResult<()> {
        let a = self.resolve(a);
        let b = self.resolve(b);

        match (&a, &b) {
            (TypeVar::Unbound(id_a), _) if !self.occurs_check(*id_a, &b) => {
                self.substitutions.insert(*id_a, b);
                Ok(())
            }
            (_, TypeVar::Unbound(id_b)) if !self.occurs_check(*id_b, &a) => {
                self.substitutions.insert(*id_b, a);
                Ok(())
            }
            (TypeVar::Rigid(ta), TypeVar::Rigid(tb)) => self.unify_types(ta, tb),
            (TypeVar::Generic(ta), TypeVar::Generic(tb)) => self.unify_types(ta, tb),
            _ => Err(SnapError::TypeError {
                message: format!("Type mismatch: {:?} vs {:?}", a, b),
                line: 0, col: 0,
            }),
        }
    }

    fn unify_types(&self, a: &Type, b: &Type) -> SnapResult<()> {
        if a == b {
            return Ok(());
        }
        match (a, b) {
            (Type::Inferred, _) | (_, Type::Inferred) => Ok(()),
            (Type::Primitive(_), Type::Primitive(_)) if a != b => {
                Err(SnapError::TypeError {
                    message: format!("Type mismatch: {:?} vs {:?}", a, b),
                    line: 0, col: 0,
                })
            }
            (Type::List(la), Type::List(lb)) => self.unify_types(la, lb),
            _ => Err(SnapError::TypeError {
                message: format!("Type mismatch: {:?} vs {:?}", a, b),
                line: 0, col: 0,
            }),
        }
    }

    fn occurs_check(&self, id: u64, var: &TypeVar) -> bool {
        match var {
            TypeVar::Unbound(other) => *other == id,
            TypeVar::Link(inner) => self.occurs_check(id, inner),
            _ => false,
        }
    }

    pub fn resolve(&self, var: &TypeVar) -> TypeVar {
        match var {
            TypeVar::Link(inner) => self.resolve(inner),
            TypeVar::Unbound(id) => {
                if let Some(sub) = self.substitutions.get(id) {
                    self.resolve(sub)
                } else {
                    var.clone()
                }
            }
            other => other.clone(),
        }
    }

    pub fn unify_all(&mut self) -> SnapResult<()> {
        let constraints = std::mem::take(&mut self.constraints);
        for constraint in &constraints {
            self.unify(&constraint.left, &constraint.right)?;
        }
        Ok(())
    }
}
```

**Verification:**
```bash
cd snap-compiler && cargo build
cd snap-compiler && cargo test
```

---

### Chunk 9: Borrow Checker

**Goal:** Validate ownership and lifetime constraints on all variable references. Track moved/borrowed states and report errors when variables are used after move.

**Depends on:** Chunks 7 + 8

**File: `src/semantic/borrow_checker.rs`**:
```rust
use crate::error::{SnapError, SnapResult};
use crate::parser::ast::*;
use crate::semantic::symbol_table::{OwnershipState, ScopedSymbolTable};

pub struct BorrowChecker;

impl BorrowChecker {
    pub fn new() -> Self {
        Self
    }

    /// Check a module for borrow/ownership violations.
    pub fn check_module(
        &mut self,
        module: &Module,
        table: &mut ScopedSymbolTable,
    ) -> SnapResult<()> {
        for stmt in &module.stmts {
            self.check_stmt(stmt, table)?;
        }
        Ok(())
    }

    pub fn check_stmt(
        &mut self,
        stmt: &Stmt,
        table: &mut ScopedSymbolTable,
    ) -> SnapResult<()> {
        match stmt {
            Stmt::Assignment { target, value, .. } => {
                // If RHS is an identifier, mark it as moved (affine semantics)
                self.check_expr_for_move(value, table)?;
                let name = match target {
                    Pattern::Ident(n) => n.clone(),
                };
                // New bindings are always owned
                table.insert(
                    &name,
                    crate::parser::ast::Type::Inferred,
                    false,
                    Span::dummy(),
                );
                Ok(())
            }
            Stmt::ExprStmt { expr, .. } => {
                self.check_expr_for_move(expr, table)?;
                Ok(())
            }
            Stmt::Return { value, .. } => {
                if let Some(expr) = value {
                    self.check_expr_for_move(expr, table)?;
                }
                Ok(())
            }
            Stmt::FunctionDef { name, params, body, .. } => {
                table.enter_scope();
                for param in params {
                    table.insert(
                        &param.name,
                        param.type_annotation.clone().unwrap_or(Type::Inferred),
                        false,
                        Span::dummy(),
                    );
                }
                for s in body {
                    self.check_stmt(s, table)?;
                }
                table.exit_scope();
                Ok(())
            }
            Stmt::If { condition, then_block, else_block, .. } => {
                self.check_expr_for_move(condition, table)?;
                table.enter_scope();
                for s in then_block {
                    self.check_stmt(s, table)?;
                }
                table.exit_scope();
                if let Some(eb) = else_block {
                    table.enter_scope();
                    for s in eb {
                        self.check_stmt(s, table)?;
                    }
                    table.exit_scope();
                }
                Ok(())
            }
            Stmt::While { condition, body, .. } => {
                self.check_expr_for_move(condition, table)?;
                table.enter_scope();
                for s in body {
                    self.check_stmt(s, table)?;
                }
                table.exit_scope();
                Ok(())
            }
            _ => Ok(()),
        }
    }

    pub fn check_expr_for_move(
        &mut self,
        expr: &Expr,
        table: &mut ScopedSymbolTable,
    ) -> SnapResult<()> {
        match expr {
            Expr::Identifier(name, span) => {
                let sym = table.lookup(name).ok_or_else(|| {
                    SnapError::Borrow {
                        message: format!("Use of undefined variable: {}", name),
                        line: span.start_line,
                        col: span.start_col,
                    }
                })?;
                if sym.ownership == OwnershipState::Moved {
                    return Err(SnapError::Borrow {
                        message: format!("Use of moved variable: {}", name),
                        line: span.start_line,
                        col: span.start_col,
                    });
                }
                // For non-Copy types, mark as moved after use
                if !self.is_copy_type(&sym.resolved_type) {
                    table.set_ownership(name, OwnershipState::Moved);
                }
                Ok(())
            }
            Expr::BinaryOp { left, right, .. } => {
                self.check_expr_for_move(left, table)?;
                self.check_expr_for_move(right, table)?;
                Ok(())
            }
            Expr::UnaryOp { expr, .. } => {
                self.check_expr_for_move(expr, table)?;
                Ok(())
            }
            Expr::Call { function, args, .. } => {
                self.check_expr_for_move(function, table)?;
                for arg in args {
                    self.check_expr_for_move(arg, table)?;
                }
                Ok(())
            }
            Expr::Literal(_) => Ok(()),
            Expr::Grouping { expr, .. } => self.check_expr_for_move(expr, table),
            _ => Ok(()),
        }
    }

    /// Returns true if a type is implicitly copyable (primitives).
    fn is_copy_type(&self, ty: &Type) -> bool {
        match ty {
            Type::Primitive(p) => matches!(p, PrimType::Int | PrimType::Float | PrimType::Bool),
            _ => false,
        }
    }
}
```

**Verification:**
```bash
cd snap-compiler && cargo build
cd snap-compiler && cargo test
```

---

### Chunk 10: Semantic Integration Pass + Full Pipeline

**Goal:** Wire GTI + Borrow Checker into the compiler pipeline and run them after parsing, before codegen.

**Depends on:** Chunks 7, 8, 9

**File: `src/semantic/mod.rs`** (update):
```rust
pub mod gti;
pub mod borrow_checker;
pub mod symbol_table;

use crate::error::SnapResult;
use crate::parser::ast::Module;
use gti::TypeInferer;
use borrow_checker::BorrowChecker;
use symbol_table::ScopedSymbolTable;

/// Run the full semantic analysis pipeline: type inference + borrow checking.
pub fn analyze(module: &Module) -> SnapResult<ScopedSymbolTable> {
    let mut table = ScopedSymbolTable::new();
    
    // Phase 1: Type Inference
    let mut inferer = TypeInferer::new();
    inferer.infer_module(module, &mut table)?;
    
    // Phase 2: Borrow Checking
    let mut checker = BorrowChecker::new();
    checker.check_module(module, &mut table)?;
    
    Ok(table)
}
```

**File: `src/main.rs`** — integrate semantic analysis with C (default) and LLVM (optional) backends:
```rust
use clap::Parser;
use snap_compiler::c_emit::emit_program::emit_program;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;
use snap_compiler::semantic;

// LLVM backend is feature-gated
#[cfg(feature = "llvm-backend")]
use snap_compiler::codegen::llvm_context::LlvmContext;
#[cfg(feature = "llvm-backend")]
use snap_compiler::codegen::lowering::Lowering;
#[cfg(feature = "llvm-backend")]
use inkwell::context::Context;

#[derive(Parser)]
#[command(name = "snapc", version, about = "Snap language compiler")]
struct Cli {
    #[arg(short, long)]
    input: String,

    #[arg(short, long)]
    output: Option<String>,

    /// Emit C source (default)
    #[arg(long, default_value = "false")]
    emit_c: bool,

    /// Emit LLVM IR (requires llvm-backend feature)
    #[arg(long, default_value = "false")]
    emit_llvm: bool,

    #[arg(long, default_value = "false")]
    print_ast: bool,

    #[arg(long, default_value = "false")]
    skip_semantic: bool,
}

fn main() -> anyhow::Result<()> {
    env_logger::init();
    let cli = Cli::parse();

    let source = std::fs::read_to_string(&cli.input)
        .map_err(|e| anyhow::anyhow!("Failed to read input file: {}", e))?;

    // Lex
    let lexer = Lexer::new(&source);
    let tokens = lexer.tokenize()?;

    // Parse
    let mut parser = Parser::new(tokens);
    let module = parser.parse()?;

    if cli.print_ast {
        println!("{:#?}", module);
    }

    // Semantic analysis
    if !cli.skip_semantic {
        let _sym_table = semantic::analyze(&module)?;
        eprintln!("Semantic analysis passed.");
    }

    // Codegen
    if cli.emit_llvm {
        #[cfg(feature = "llvm-backend")]
        {
            let context = Context::create();
            let llvm = LlvmContext::new(&context, "snap_module")?;
            let mut lowering = Lowering::new(&llvm);
            lowering.compile_module(&module)?;
            llvm.verify()?;
            let output_path = cli.output.unwrap_or_else(|| "output.ll".to_string());
            if output_path.ends_with(".ll") {
                llvm.write_ir(&output_path)?;
                eprintln!("Written LLVM IR to {}", output_path);
            } else {
                llvm.write_bitcode(&output_path)?;
                eprintln!("Written bitcode to {}", output_path);
            }
        }
        #[cfg(not(feature = "llvm-backend"))]
        {
            anyhow::bail!("LLVM backend not enabled. Rebuild with --features llvm-backend");
        }
    } else {
        // Default: emit C
        let c_source = emit_program(&module);
        let output_path = cli.output.unwrap_or_else(|| "output.c".to_string());
        std::fs::write(&output_path, &c_source)?;
        eprintln!("Written C source to {}", output_path);

        if cli.emit_c {
            let bin_path = output_path.replace(".c", "");
            let status = std::process::Command::new("gcc")
                .args(["-O3", "-o", &bin_path, &output_path])
                .status()?;
            if status.success() {
                eprintln!("Compiled to binary: {}", bin_path);
            }
        }
    }

    Ok(())
}
```

**Verification:**
```bash
cd snap-compiler

# Test with a valid program (default C backend)
cat > test_valid.snap << 'EOF'
def add(a, b):
    return a + b

def main():
    let x = 1
    let y = 2
    return add(x, y)
EOF

cargo run -- --input test_valid.snap -o test_valid.c
cat test_valid.c

# Test borrow check catches use-after-move
cat > test_borrow_err.snap << 'EOF'
def main():
    let x = [1, 2, 3]
    let y = x
    let z = x  # error: x was moved
EOF

cargo run -- --input test_borrow_err.snap && echo "SHOULD HAVE FAILED" || echo "Correctly caught borrow error"
```

---

### Chunk 11: LLVM IR Codegen (Optional, Feature-Gated)

**Goal:** Wrap the LLVM context and lowering logic behind the `llvm-backend` feature flag. Only compiled when `--features llvm-backend` is passed.

**Depends on:** Chunks 1 + 4 + 10

**File: `src/codegen/mod.rs`** (feature-gated in lib.rs):
```rust
pub mod llvm_context;
pub mod lowering;
```

**File: `src/codegen/llvm_context.rs`**:
```rust
use anyhow::Result;
use inkwell::context::Context;
use inkwell::builder::Builder;
use inkwell::module::Module;
use inkwell::targets::{InitializationConfig, Target};
use inkwell::IntPredicate;

pub struct LlvmContext<'ctx> {
    pub context: &'ctx Context,
    pub module: Module<'ctx>,
    pub builder: Builder<'ctx>,
    pub i64_type: inkwell::types::IntType<'ctx>,
    pub f64_type: inkwell::types::FloatType<'ctx>,
    pub bool_type: inkwell::types::IntType<'ctx>,
    pub i8_type: inkwell::types::IntType<'ctx>,
    pub void_type: inkwell::types::VoidType<'ctx>,
    pub unit_type: inkwell::types::StructType<'ctx>,
}

impl<'ctx> LlvmContext<'ctx> {
    pub fn new(context: &'ctx Context, module_name: &str) -> Result<Self> {
        Target::initialize_native(&InitializationConfig::default())?;
        let module = context.create_module(module_name);
        let builder = context.create_builder();
        let i64_type = context.i64_type();
        let f64_type = context.f64_type();
        let bool_type = context.bool_type();
        let i8_type = context.i8_type();
        let void_type = context.void_type();
        let unit_type = context.struct_type(&[], false);
        Ok(Self { context, module, builder, i64_type, f64_type, bool_type, i8_type, void_type, unit_type })
    }

    pub fn snap_type_to_llvm(&self, snap_type: &crate::parser::ast::Type) -> inkwell::types::BasicTypeEnum<'ctx> {
        match snap_type {
            crate::parser::ast::Type::Primitive(prim) => self.prim_type_to_llvm(prim).as_basic_type_enum(),
            crate::parser::ast::Type::List(elem_type) => {
                let elem_llvm = self.snap_type_to_llvm(elem_type);
                let ptr_type = elem_llvm.ptr_type(inkwell::AddressSpace::Generic);
                self.context.struct_type(&[ptr_type.into(), self.i64_type.into(), self.i64_type.into()], false).as_basic_type_enum()
            }
            crate::parser::ast::Type::Inferred => self.i64_type.as_basic_type_enum(),
            _ => self.i64_type.as_basic_type_enum(),
        }
    }

    pub fn prim_type_to_llvm(&self, prim: &crate::parser::ast::PrimType) -> inkwell::types::BasicType<'ctx> {
        match prim {
            crate::parser::ast::PrimType::Int => self.i64_type.as_basic_type_enum(),
            crate::parser::ast::PrimType::Float => self.f64_type.as_basic_type_enum(),
            crate::parser::ast::PrimType::Bool => self.bool_type.as_basic_type_enum(),
            crate::parser::ast::PrimType::Str => {
                let ptr_type = self.i8_type.ptr_type(inkwell::AddressSpace::Generic);
                self.context.struct_type(&[ptr_type.into(), self.i64_type.into()], false).as_basic_type_enum()
            }
            crate::parser::ast::PrimType::NoneType => self.context.struct_type(&[], false).as_basic_type_enum(),
        }
    }

    pub fn i64(&self, val: i64) -> inkwell::values::IntValue<'ctx> {
        self.i64_type.const_int(val as u64, false)
    }
    pub fn f64(&self, val: f64) -> inkwell::values::FloatValue<'ctx> {
        self.f64_type.const_float(val)
    }
    pub fn bool_val(&self, val: bool) -> inkwell::values::IntValue<'ctx> {
        self.bool_type.const_int(if val { 1 } else { 0 }, false)
    }
    pub fn print_ir(&self) -> String { self.module.print_to_string().to_string() }
    pub fn verify(&self) -> Result<()> {
        if let Err(errors) = self.module.verify() {
            anyhow::bail!("LLVM verification failed: {}", errors.to_string_lossy());
        }
        Ok(())
    }
    pub fn write_bitcode(&self, path: &str) -> Result<()> {
        self.module.write_bitcode_to_path(std::path::Path::new(path))?;
        Ok(())
    }
    pub fn write_ir(&self, path: &str) -> Result<()> {
        std::fs::write(path, self.print_ir())?;
        Ok(())
    }
}
```

**File: `src/codegen/lowering.rs`**:
```rust
use crate::codegen::llvm_context::LlvmContext;
use crate::error::{SnapError, SnapResult};
use crate::parser::ast::*;
use inkwell::values::{AnyValue, BasicValue, BasicValueEnum};
use inkwell::IntPredicate;

pub struct Lowering<'a, 'ctx> {
    pub llvm: &'a LlvmContext<'ctx>,
    pub named_values: std::collections::HashMap<String, inkwell::values::PointerValue<'ctx>>,
    pub fn_value: Option<inkwell::values::FunctionValue<'ctx>>,
}

impl<'a, 'ctx> Lowering<'a, 'ctx> {
    pub fn new(llvm: &'a LlvmContext<'ctx>) -> Self {
        Self { llvm, named_values: std::collections::HashMap::new(), fn_value: None }
    }

    pub fn compile_module(&mut self, module: &Module) -> SnapResult<()> {
        for stmt in &module.stmts { self.compile_stmt(stmt)?; }
        Ok(())
    }

    pub fn compile_stmt(&mut self, stmt: &Stmt) -> SnapResult<()> {
        match stmt {
            Stmt::Assignment { target, value, .. } => {
                let name = match target { Pattern::Ident(n) => n.clone() };
                let compiled_value = self.compile_expr(value)?;
                let llvm_type = compiled_value.get_type();
                let alloca = self.llvm.builder.build_alloca(llvm_type, &name);
                self.llvm.builder.build_store(alloca, compiled_value);
                self.named_values.insert(name, alloca);
                Ok(())
            }
            Stmt::ExprStmt { expr, .. } => { self.compile_expr(expr)?; Ok(()) }
            Stmt::If { condition, then_block, else_block, .. } => {
                let cond_val = self.compile_expr(condition)?;
                let cond_i1 = match cond_val {
                    BasicValueEnum::IntValue(i) => i,
                    _ => return Err(SnapError::Codegen("If condition must be boolean".into())),
                };
                let current_fn = self.fn_value.ok_or_else(|| SnapError::Codegen("Cannot compile 'if' outside a function".into()))?;
                let then_bb = self.llvm.context.append_basic_block(current_fn, "then");
                let else_bb = self.llvm.context.append_basic_block(current_fn, "else");
                let merge_bb = self.llvm.context.append_basic_block(current_fn, "ifcont");
                self.llvm.builder.build_conditional_branch(cond_i1, then_bb, else_bb);
                self.llvm.builder.position_at_end(then_bb);
                for s in then_block { self.compile_stmt(s)?; }
                self.llvm.builder.build_unconditional_branch(merge_bb);
                self.llvm.builder.position_at_end(else_bb);
                if let Some(eb) = else_block { for s in eb { self.compile_stmt(s)?; } }
                self.llvm.builder.build_unconditional_branch(merge_bb);
                self.llvm.builder.position_at_end(merge_bb);
                Ok(())
            }
            Stmt::Return { value, .. } => {
                if let Some(expr) = value { let val = self.compile_expr(expr)?; self.llvm.builder.build_return(Some(&val)); }
                else { self.llvm.builder.build_return(None); }
                Ok(())
            }
            Stmt::FunctionDef { name, params, body, .. } => {
                let param_types: Vec<inkwell::types::BasicTypeEnum<'ctx>> = params.iter().map(|_| self.llvm.i64_type.into()).collect();
                let fn_type = self.llvm.i64_type.fn_type(&param_types, false);
                let fn_val = self.llvm.module.add_function(name, fn_type, None);
                let entry_bb = self.llvm.context.append_basic_block(fn_val, "entry");
                self.llvm.builder.position_at_end(entry_bb);
                self.fn_value = Some(fn_val);
                for (i, param) in params.iter().enumerate() {
                    let param_val = fn_val.get_nth_param(i as u32).unwrap();
                    let alloca = self.llvm.builder.build_alloca(self.llvm.i64_type, &param.name);
                    self.llvm.builder.build_store(alloca, param_val);
                    self.named_values.insert(param.name.clone(), alloca);
                }
                for s in body { self.compile_stmt(s)?; }
                if !body.iter().any(|s| matches!(s, Stmt::Return { .. })) {
                    self.llvm.builder.build_return(Some(&self.llvm.i64(0)));
                }
                Ok(())
            }
            Stmt::While { condition, body, .. } => {
                let current_fn = self.fn_value.ok_or_else(|| SnapError::Codegen("Cannot compile 'while' outside a function".into()))?;
                let cond_bb = self.llvm.context.append_basic_block(current_fn, "whilecond");
                let loop_bb = self.llvm.context.append_basic_block(current_fn, "whilebody");
                let after_bb = self.llvm.context.append_basic_block(current_fn, "whileafter");
                self.llvm.builder.build_unconditional_branch(cond_bb);
                self.llvm.builder.position_at_end(cond_bb);
                let cond_val = self.compile_expr(condition)?;
                let cond_i1 = match cond_val {
                    BasicValueEnum::IntValue(i) => i,
                    _ => return Err(SnapError::Codegen("While condition must be boolean".into())),
                };
                self.llvm.builder.build_conditional_branch(cond_i1, loop_bb, after_bb);
                self.llvm.builder.position_at_end(loop_bb);
                for s in body { self.compile_stmt(s)?; }
                self.llvm.builder.build_unconditional_branch(cond_bb);
                self.llvm.builder.position_at_end(after_bb);
                Ok(())
            }
            _ => Ok(()),
        }
    }

    pub fn compile_expr(&mut self, expr: &Expr) -> SnapResult<BasicValueEnum<'ctx>> {
        match expr {
            Expr::Literal(lit) => match lit {
                Lit::Int(val, _) => Ok(self.llvm.i64(*val).into()),
                Lit::Float(val, _) => Ok(self.llvm.f64(*val).into()),
                Lit::Bool(val, _) => Ok(self.llvm.bool_val(*val).into()),
                Lit::None(_) => Ok(self.llvm.i64(0).into()),
                Lit::String(val, _) => Ok(self.llvm.builder.build_global_string_ptr(val, "str").as_pointer_value().into()),
                Lit::List(_, _) => {
                    let list_type = self.llvm.context.struct_type(&[
                        self.llvm.i8_type.ptr_type(inkwell::AddressSpace::Generic).into(),
                        self.llvm.i64_type.into(),
                        self.llvm.i64_type.into(),
                    ], false);
                    let null_ptr = self.llvm.i8_type.ptr_type(inkwell::AddressSpace::Generic).const_zero();
                    Ok(list_type.const_named_struct(&[null_ptr.into(), self.llvm.i64(0).into(), self.llvm.i64(0).into()]).into())
                }
            },
            Expr::Identifier(name, _span) => {
                let ptr = self.named_values.get(name).ok_or_else(|| SnapError::Codegen(format!("Undefined variable: {}", name)))?;
                Ok(self.llvm.builder.build_load(self.llvm.i64_type, *ptr, name))
            }
            Expr::BinaryOp { left, op, right, .. } => {
                let left_val = self.compile_expr(left)?;
                let right_val = self.compile_expr(right)?;
                match (left_val, right_val) {
                    (BasicValueEnum::IntValue(l), BasicValueEnum::IntValue(r)) => {
                        let result = match op {
                            BinOp::Add => self.llvm.builder.build_int_add(l, r, "addtmp"),
                            BinOp::Sub => self.llvm.builder.build_int_sub(l, r, "subtmp"),
                            BinOp::Mul => self.llvm.builder.build_int_mul(l, r, "multmp"),
                            BinOp::Div => self.llvm.builder.build_int_signed_div(l, r, "divtmp"),
                            BinOp::Mod => self.llvm.builder.build_int_signed_rem(l, r, "modtmp"),
                            BinOp::Eq => self.llvm.builder.build_int_z_extend(self.llvm.builder.build_int_compare(IntPredicate::EQ, l, r, "eqtmp"), self.llvm.i64_type, "eq_ext"),
                            BinOp::Ne => self.llvm.builder.build_int_z_extend(self.llvm.builder.build_int_compare(IntPredicate::NE, l, r, "netmp"), self.llvm.i64_type, "ne_ext"),
                            BinOp::Lt => self.llvm.builder.build_int_z_extend(self.llvm.builder.build_int_compare(IntPredicate::SLT, l, r, "lttmp"), self.llvm.i64_type, "lt_ext"),
                            BinOp::Gt => self.llvm.builder.build_int_z_extend(self.llvm.builder.build_int_compare(IntPredicate::SGT, l, r, "gttmp"), self.llvm.i64_type, "gt_ext"),
                            BinOp::Le => self.llvm.builder.build_int_z_extend(self.llvm.builder.build_int_compare(IntPredicate::SLE, l, r, "letmp"), self.llvm.i64_type, "le_ext"),
                            BinOp::Ge => self.llvm.builder.build_int_z_extend(self.llvm.builder.build_int_compare(IntPredicate::SGE, l, r, "getmp"), self.llvm.i64_type, "ge_ext"),
                            BinOp::And | BinOp::Or => return Err(SnapError::Codegen("Logical ops handled at AST level".into())),
                        };
                        Ok(result.into())
                    }
                    _ => Err(SnapError::Codegen("Type mismatch in binary operation".into())),
                }
            }
            Expr::UnaryOp { op, expr, .. } => {
                let val = self.compile_expr(expr)?.into_int_value();
                match op {
                    UnOp::Neg => Ok(self.llvm.builder.build_int_neg(val, "negtmp").into()),
                    UnOp::Not => {
                        let zero = self.llvm.i64_type.const_zero();
                        let cmp = self.llvm.builder.build_int_compare(IntPredicate::EQ, val, zero, "nottmp");
                        Ok(self.llvm.builder.build_int_z_extend(cmp, self.llvm.i64_type, "not_ext").into())
                    }
                }
            }
            Expr::Call { function, args, .. } => {
                let fn_name = match function.as_ref() {
                    Expr::Identifier(name, _) => name.clone(),
                    _ => return Err(SnapError::Codegen("Indirect calls not yet supported".into())),
                };
                let fn_val = self.llvm.module.get_function(&fn_name).ok_or_else(|| SnapError::Codegen(format!("Undefined function: {}", fn_name)))?;
                let mut arg_values: Vec<BasicValueEnum<'ctx>> = Vec::new();
                for arg in args { arg_values.push(self.compile_expr(arg)?); }
                let call_site = self.llvm.builder.build_call(fn_val, &arg_values.iter().map(|a| *a).collect::<Vec<_>>(), &format!("{}_call", fn_name));
                Ok(call_site.try_as_basic_value().left().unwrap_or_else(|| self.llvm.i64(0).into()))
            }
            _ => Err(SnapError::Codegen(format!("Unsupported expression: {:?}", expr))),
        }
    }
}
```

**Verification:**
```bash
cd snap-compiler && cargo build --features llvm-backend
cd snap-compiler && cargo test --features llvm-backend
```

---

### Chunk 12: Optimization Passes, Integration Tests & Final CLI

**Goal:** LLVM optimization passes, comprehensive integration tests for both backends, and the final polished CLI. This is the final chunk.

**Depends on:** All prior chunks

**File: `src/optimizer/mod.rs`**:
```rust
pub mod region_pass;

use inkwell::passes::PassManager;
use inkwell::module::Module;

pub fn optimize(module: &Module, optimization_level: u32) {
    let pass_manager = PassManager::create(module);
    pass_manager.add_instruction_combining_pass();
    pass_manager.add_reassociate_pass();
    pass_manager.add_gvn_pass();
    pass_manager.add_cfg_simplification_pass();
    pass_manager.add_promote_memory_to_register_pass();
    pass_manager.add_dead_store_elimination_pass();
    pass_manager.add_aggressive_dce_pass();
    if optimization_level >= 2 {
        pass_manager.add_function_inlining_pass();
        pass_manager.add_sroa_pass();
    }
    if optimization_level >= 3 {
        pass_manager.add_licm_pass();
        pass_manager.add_loop_unswitch_pass();
        pass_manager.add_loop_vectorize_pass();
    }
    pass_manager.run();
}
```

**File: `src/optimizer/region_pass.rs`**:
```rust
use inkwell::module::Module;

pub struct RegionPromotionPass;

impl RegionPromotionPass {
    pub fn new() -> Self { Self }
    pub fn run_on_module(&self, _module: &Module) -> u32 {
        log::info!("RegionPromotionPass: scan for promotable region allocations");
        0
    }
}
```

**File: `tests/integration_c.rs`** — integration tests for C backend:
```rust
use snap_compiler::c_emit::emit_program::emit_program;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;
use snap_compiler::semantic;

fn compile_to_c(source: &str) -> Result<String, String> {
    let tokens = Lexer::new(source).tokenize().map_err(|e| format!("Lex: {}", e))?;
    let mut parser = Parser::new(tokens);
    let module = parser.parse().map_err(|e| format!("Parse: {}", e))?;
    semantic::analyze(&module).map_err(|e| format!("Semantic: {}", e))?;
    Ok(emit_program(&module))
}

#[test]
fn test_c_pipeline_arithmetic() {
    let c = compile_to_c("let x = 1 + 2 * 3").unwrap();
    assert!(c.contains("(1 + (2 * 3))"), "C must contain arithmetic");
}

#[test]
fn test_c_pipeline_function() {
    let c = compile_to_c("def foo(x):\n    return x\n").unwrap();
    assert!(c.contains("int64_t foo("));
}

#[test]
fn test_c_pipeline_if_else() {
    let c = compile_to_c("\
def max(a, b):
    if a > b:
        return a
    else:
        return b
").unwrap();
    assert!(c.contains("if"));
    assert!(c.contains("else"));
}

#[test]
fn test_semantic_type_error() {
    let result = compile_to_c("let x = 1 + \"hello\"");
    assert!(result.is_err(), "Should reject type mismatch");
}

#[test]
fn test_semantic_borrow_error() {
    let result = compile_to_c("\
def main():
    let x = [1, 2]
    let y = x
    let z = x
");
    assert!(result.is_err(), "Should reject use after move");
}
```

**File: `tests/integration_llvm.rs`** — integration tests for LLVM backend (feature-gated):
```rust
#![cfg(feature = "llvm-backend")]

use inkwell::context::Context;
use snap_compiler::codegen::llvm_context::LlvmContext;
use snap_compiler::codegen::lowering::Lowering;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;
use snap_compiler::semantic;

fn compile_to_ir(source: &str) -> Result<String, String> {
    let tokens = Lexer::new(source).tokenize().map_err(|e| format!("Lex: {}", e))?;
    let mut parser = Parser::new(tokens);
    let module = parser.parse().map_err(|e| format!("Parse: {}", e))?;
    semantic::analyze(&module).map_err(|e| format!("Semantic: {}", e))?;
    let context = Context::create();
    let llvm = LlvmContext::new(&context, "test").map_err(|e| e.to_string())?;
    let mut lowering = Lowering::new(&llvm);
    lowering.compile_module(&module).map_err(|e| format!("Codegen: {}", e))?;
    llvm.verify().map_err(|e| format!("Verify: {}", e))?;
    Ok(llvm.print_ir())
}

#[test]
fn test_llvm_arithmetic() {
    let ir = compile_to_ir("let x = 1 + 2 * 3").unwrap();
    assert!(ir.contains("mul"));
    assert!(ir.contains("add"));
}

#[test]
fn test_llvm_function() {
    let ir = compile_to_ir("def foo():\n    return 1\n").unwrap();
    assert!(ir.contains("define"));
}

#[test]
fn test_llvm_if_else() {
    let source = "\
def max(a, b):
    if a > b:
        return a
    else:
        return b
";
    let ir = compile_to_ir(source).unwrap();
    assert!(ir.contains("icmp"));
    assert!(ir.contains("br"));
}

#[test]
fn test_while_loop_codegen() {
    let source = "\
def count(n):
    let i = 0
    while i < n:
        i = i + 1
    return i
";
    let ir = compile_to_ir(source).unwrap();
    assert!(ir.contains("whilecond"));
}
```

**File: `src/main.rs`** — final polished CLI with dual backend support:
```rust
use clap::Parser;
use snap_compiler::c_emit::emit_program::emit_program;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;
use snap_compiler::semantic;
use std::path::Path;

#[cfg(feature = "llvm-backend")]
use snap_compiler::codegen::llvm_context::LlvmContext;
#[cfg(feature = "llvm-backend")]
use snap_compiler::codegen::lowering::Lowering;
#[cfg(feature = "llvm-backend")]
use snap_compiler::optimizer;
#[cfg(feature = "llvm-backend")]
use inkwell::context::Context;

#[derive(Parser)]
#[command(name = "snapc", version, about = "Snap language compiler")]
#[command(after_help = "Examples:
  snapc -i input.snap -o output.c     # compile to C source (default)
  snapc -i input.snap -o output.ll    # compile to LLVM IR (--features llvm-backend)
  snapc -i input.snap --print-ast     # dump AST (debug)
  snapc -i input.snap --emit-c        # emit C and compile with gcc -O3
  snapc -i input.snap --emit-llvm     # emit LLVM IR to stdout
  snapc -i input.snap -O3             # compile with optimization (LLVM path)
")]
struct Cli {
    #[arg(short, long)]
    input: String,

    #[arg(short, long)]
    output: Option<String>,

    #[arg(long, default_value = "false")]
    emit_c: bool,

    #[arg(long, default_value = "false")]
    emit_llvm: bool,

    #[arg(long, default_value = "false")]
    print_ast: bool,

    #[arg(long, default_value = "false")]
    skip_semantic: bool,

    #[arg(short = 'O', default_value = "0")]
    optimize: u32,
}

fn main() -> anyhow::Result<()> {
    env_logger::init();
    let cli = Cli::parse();

    let source = std::fs::read_to_string(&cli.input)
        .map_err(|e| anyhow::anyhow!("Failed to read '{}': {}", cli.input, e))?;

    // Phase 1: Lex
    let lexer = Lexer::new(&source);
    let tokens = lexer.tokenize()?;
    log::info!("Lex: {} tokens", tokens.len());

    // Phase 2: Parse
    let mut parser = Parser::new(tokens);
    let module = parser.parse()?;
    log::info!("Parse: {} statements", module.stmts.len());

    if cli.print_ast {
        println!("{:#?}", module);
    }

    // Phase 3: Semantic Analysis
    if !cli.skip_semantic {
        let sym_table = semantic::analyze(&module)?;
        log::info!("Semantic analysis passed ({} symbols)", sym_table.scopes.iter().map(|s| s.len()).sum::<usize>());
    }

    // Phase 4: Codegen
    if cli.emit_llvm {
        #[cfg(feature = "llvm-backend")]
        {
            let context = Context::create();
            let llvm = LlvmContext::new(&context, "snap_module")?;
            let mut lowering = Lowering::new(&llvm);
            lowering.compile_module(&module)?;

            if cli.optimize > 0 {
                optimizer::optimize(&llvm.module, cli.optimize);
                log::info!("Optimization level {} applied", cli.optimize);
            }

            llvm.verify()?;

            let output_path = cli.output.unwrap_or_else(|| "output.ll".to_string());
            let path = Path::new(&output_path);
            match path.extension().and_then(|e| e.to_str()) {
                Some("ll") => { llvm.write_ir(&output_path)?; eprintln!("Written LLVM IR to {}", output_path); }
                Some("bc") => { llvm.write_bitcode(&output_path)?; eprintln!("Written bitcode to {}", output_path); }
                _ => { llvm.write_ir(&output_path)?; eprintln!("Written LLVM IR to {} (default .ll)", output_path); }
            }

            if cli.emit_llvm {
                println!("{}", llvm.print_ir());
            }
        }
        #[cfg(not(feature = "llvm-backend"))]
        {
            anyhow::bail!("LLVM backend not enabled. Rebuild with: cargo build --features llvm-backend");
        }
    } else {
        // Default: emit C source
        let c_source = emit_program(&module);
        let output_path = cli.output.unwrap_or_else(|| "output.c".to_string());
        std::fs::write(&output_path, &c_source)?;
        eprintln!("Written C source to {}", output_path);

        if cli.emit_c {
            let bin_path = output_path.replace(".c", "");
            let status = std::process::Command::new("gcc")
                .args(["-O3", "-o", &bin_path, &output_path])
                .status()?;
            if status.success() {
                eprintln!("Compiled to binary: {}", bin_path);
            }
        }
    }

    Ok(())
}
```

**Final verification:**
```bash
cd snap-compiler

# Run all C-backend tests
cargo test

# Run LLVM-backend tests (requires feature)
cargo test --features llvm-backend

# Test the C pipeline end-to-end
cargo run -- --input test_valid.snap -o test_output.c
cat test_output.c
gcc -O3 -o test_output test_output.c && ./test_output

# Test the LLVM pipeline (requires feature)
cargo run --features llvm-backend -- --input test_valid.snap -o test_output.ll
llc -filetype=obj test_output.ll -o test_output.o

# Build in release mode
cargo build --release
cargo build --release --features llvm-backend
```

---

## 9. Milestones

### First Light Milestone

**Status:** Achieved at the end of **Chunk 4**.

The compiler can:
- Tokenize Snap source code (including indentation tracking)
- Parse into a typed AST (Module > Stmt > Expr > Lit)
- Print a formatted AST representation to stdout
- Handle: function definitions, let bindings, if/else, while loops, arithmetic expressions, string literals, list literals, region blocks, comments

**Verification command:**
```bash
cd snap-compiler && cargo run -- --input test_input.snap --print-ast
```

### Hello World Milestone

**Status:** Achieved at the end of **Chunk 6**.

The compiler can:
- Emit valid C source for integer/float/bool literals and arithmetic
- Emit C variable declarations and assignments
- Emit C expressions with proper operator precedence
- Emit C function definitions with typed parameters
- Emit if/else and while control flow in C
- Produce a `.c` file that compiles with `gcc -O3`
- Run the resulting binary and verify correct output

**Verification command:**
```bash
cd snap-compiler && cat > hello.snap << 'EOF'
def main():
    let x = 5
    let y = x + 3
    return y
EOF
cargo run -- --input hello.snap -o hello.c
# Expected output (hello.c):
# /* Generated by snapc — Snap Compiler */
# #include <stdint.h>
# ...
# int64_t main() {
#     int64_t x = 5;
#     int64_t y = (x + 3);
#     return y;
# }
gcc -O3 -o hello hello.c && ./hello
echo $?   # should print 8
```

### LLVM Backend Milestone

**Status:** Achieved at the end of **Chunk 12** (with `--features llvm-backend`).

The compiler can:
- Generate valid LLVM IR for integer/float/bool literals and arithmetic
- Compile variable bindings (alloca + store) and identifier references (load)
- Compile binary/unary operations to LLVM instructions
- Emit `.ll` files that pass LLVM verification
- Compile simple functions with parameters
- Handle if/else and while control flow at the IR level

**Verification command:**
```bash
cd snap-compiler && cargo run --features llvm-backend -- --input hello.snap -o hello.ll
# Expected output:
# define i64 @main() {
# entry:
#   %x = alloca i64
#   store i64 5, i64* %x
#   %y = alloca i64
#   %0 = load i64, i64* %x
#   %addtmp = add i64 %0, 3
#   store i64 %addtmp, i64* %y
#   %1 = load i64, i64* %y
#   ret i64 %1
# }
llc -filetype=obj hello.ll -o hello.o
```

---

## 10. Test File Templates

### `tests/lexer_test.rs`
Tests tokenization fundamentals. Created in Chunk 2.

### `tests/first_light.rs`
Tests parsing fundamentals. Created in Chunk 4.

### `tests/hello_world_c.rs`
Tests C emission for simple programs. Created in Chunk 6.

### `tests/integration_c.rs`
Tests the full C pipeline end-to-end. Created in Chunk 12.

### `tests/integration_llvm.rs`
Tests the full LLVM pipeline end-to-end (feature-gated). Created in Chunk 12.

### Template for new test files (C backend):
```rust
// tests/<feature>.rs
// Tests for a specific Snap language feature (C pipeline)

use snap_compiler::c_emit::emit_program::emit_program;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;
use snap_compiler::semantic;

/// Helper: compile Snap source to C string, running full pipeline.
fn compile(source: &str) -> Result<String, String> {
    let tokens = Lexer::new(source).tokenize().map_err(|e| format!("Lex: {}", e))?;
    let mut parser = Parser::new(tokens);
    let module = parser.parse().map_err(|e| format!("Parse: {}", e))?;
    semantic::analyze(&module).map_err(|e| format!("Semantic: {}", e))?;
    Ok(emit_program(&module))
}

/// Helper: assert that the C output contains a substring.
fn assert_c_contains(source: &str, expected: &str) {
    let c = compile(source).unwrap_or_else(|e| panic!("Compilation failed: {}", e));
    assert!(c.contains(expected), "C output should contain '{}' but got:\n{}", expected, c);
}

/// Helper: assert that compilation fails with an expected error.
fn assert_compilation_fails(source: &str) {
    assert!(compile(source).is_err(), "Expected compilation to fail, but it succeeded");
}
```

Template usage:
```rust
#[test]
fn test_feature_x() {
    assert_c_contains("let x = 42", "42");
}

#[test]
fn test_feature_x_error() {
    assert_compilation_fails("let x = 1 + \"hello\"");
}
```

### Template for new test files (LLVM backend):
```rust
// tests/<feature>.rs
// Tests for a specific Snap language feature (LLVM pipeline)

#![cfg(feature = "llvm-backend")]

use inkwell::context::Context;
use snap_compiler::codegen::llvm_context::LlvmContext;
use snap_compiler::codegen::lowering::Lowering;
use snap_compiler::lexer::Lexer;
use snap_compiler::parser::Parser;
use snap_compiler::semantic;

fn compile(source: &str) -> Result<String, String> {
    let tokens = Lexer::new(source).tokenize().map_err(|e| format!("Lex: {}", e))?;
    let mut parser = Parser::new(tokens);
    let module = parser.parse().map_err(|e| format!("Parse: {}", e))?;
    semantic::analyze(&module).map_err(|e| format!("Semantic: {}", e))?;
    let context = Context::create();
    let llvm = LlvmContext::new(&context, "test").map_err(|e| e.to_string())?;
    let mut lowering = Lowering::new(&llvm);
    lowering.compile_module(&module).map_err(|e| format!("Codegen: {}", e))?;
    llvm.verify().map_err(|e| format!("Verify: {}", e))?;
    Ok(llvm.print_ir())
}

fn assert_ir_contains(source: &str, expected: &str) {
    let ir = compile(source).unwrap_or_else(|e| panic!("Compilation failed: {}", e));
    assert!(ir.contains(expected), "IR should contain '{}' but got:\n{}", expected, ir);
}

fn assert_compilation_fails(source: &str) {
    assert!(compile(source).is_err(), "Expected compilation to fail, but it succeeded");
}
```

---

## Appendix A: Full Dependency Notes

### LLVM Version Compatibility

| `inkwell` version | LLVM version | Feature flag |
|---|---|---|
| 0.9.x | LLVM 18 | `llvm18-0` |
| 0.8.x | LLVM 17 | `llvm17-0` |
| 0.7.x | LLVM 16 | `llvm16-0` |
| 0.6.x | LLVM 15 | `llvm15-0` |
| 0.5.x | LLVM 14 | `llvm14-0` |
| 0.4.x | LLVM 13 | `llvm13-0` |
| 0.3.x | LLVM 12 | `llvm12-0` |
| 0.2.x | LLVM 11 | `llvm11-0` |

Check your system LLVM version with `llvm-config --version`. Adjust the feature flag in `Cargo.toml` accordingly.

### Installing LLVM 18 (macOS)
```bash
brew install llvm@18
export LLVM_SYS_180_PREFIX=$(brew --prefix llvm@18)
export PATH="$LLVM_SYS_180_PREFIX/bin:$PATH"
```

### Installing LLVM 18 (Ubuntu/Debian)
```bash
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 18
export LLVM_SYS_180_PREFIX=/usr/lib/llvm-18
```

### Key `inkwell` API Reference (v0.9)

| Rust API | Purpose |
|---|---|
| `context.i64_type()` | Create `i64` type |
| `context.f64_type()` | Create `double` type |
| `context.bool_type()` | Create `i1` type |
| `context.void_type()` | Create `void` type |
| `context.struct_type(&[field_types], packed)` | Create struct type |
| `context.create_module("name")` | Create a named module |
| `context.create_builder()` | Create IR builder |
| `int_type.const_int(val, sign_extend)` | Integer constant |
| `float_type.const_float(val)` | Float constant |
| `builder.build_alloca(ty, "name")` | Stack allocation |
| `builder.build_store(ptr, val)` | Store to pointer |
| `builder.build_load(ty, ptr, "name")` | Load from pointer |
| `builder.build_int_add(l, r, "name")` | Integer add |
| `builder.build_int_sub(l, r, "name")` | Integer sub |
| `builder.build_int_mul(l, r, "name")` | Integer mul |
| `builder.build_int_signed_div(l, r, "name")` | Signed div |
| `builder.build_int_compare(pred, l, r, "name")` | Integer comparison |
| `builder.build_float_add(l, r, "name")` | Float add |
| `builder.build_call(fn, &args, "name")` | Function call |
| `builder.build_return(val)` | Return value |
| `builder.build_conditional_branch(cond, then, else)` | If/else branch |
| `builder.build_unconditional_branch(target)` | Jump |
| `builder.build_global_string_ptr(val, "name")` | String constant |
| `context.append_basic_block(fn, "name")` | Create basic block |
| `builder.position_at_end(bb)` | Set insertion point |
| `module.add_function("name", fn_type, linkage)` | Declare function |
| `module.get_function("name")` | Look up function |
| `module.verify()` | Verify module |
| `module.print_to_string()` | Dump IR text |
| `module.write_bitcode_to_path(path)` | Write .bc file |

---

## Appendix B: Cargo.toml (Full)

```toml
[package]
name = "snap-compiler"
version = "0.1.0"
edition = "2021"
description = "Snap programming language compiler — C transpilation (default) with optional LLVM backend"
authors = ["Snap Developers"]
license = "MIT"

[dependencies]
inkwell = { version = "0.9", features = ["llvm18-0"], optional = true }
clap = { version = "4.5", features = ["derive"] }
thiserror = "2"
anyhow = "1"
log = "0.4"
env_logger = "0.11"
logos = "0.15"

[dev-dependencies]
pretty_assertions = "1"

[features]
default = []
llvm-backend = ["dep:inkwell"]

[profile.release]
lto = true
codegen-units = 1
opt-level = 3
strip = true

[profile.dev]
opt-level = 0
debug = true

[[test]]
name = "lexer_test"
path = "tests/lexer_test.rs"

[[test]]
name = "first_light"
path = "tests/first_light.rs"

[[test]]
name = "hello_world_c"
path = "tests/hello_world_c.rs"

[[test]]
name = "integration_c"
path = "tests/integration_c.rs"

[[test]]
name = "integration_llvm"
path = "tests/integration_llvm.rs"
required-features = ["llvm-backend"]

[lib]
name = "snap_compiler"
path = "src/lib.rs"

[[bin]]
name = "snapc"
path = "src/main.rs"
```

---

## Appendix C: Quick-Start Cheat Sheet

```bash
# Clone and enter the compiler directory
cd snap-compiler

# Build (C backend only — no LLVM dependency)
cargo build

# Build with optional LLVM backend
cargo build --features llvm-backend

# Run all tests
cargo test

# Run LLVM tests (requires feature)
cargo test --features llvm-backend

# Compile a Snap file to C (default)
cargo run -- --input hello.snap -o hello.c

# Compile C with gcc -O3 and run
gcc -O3 -o hello hello.c && ./hello

# Emit C and auto-compile
cargo run -- --input hello.snap --emit-c

# Compile to LLVM IR (requires feature)
cargo run --features llvm-backend -- --input hello.snap -o hello.ll

# Compile with LLVM optimization
cargo run --features llvm-backend -- --input hello.snap -o hello.ll -O3

# Compile to bitcode (requires feature)
cargo run --features llvm-backend -- --input hello.snap -o hello.bc

# Debug: dump AST
cargo run -- --input hello.snap --print-ast

# Debug: emit LLVM IR to stdout (requires feature)
cargo run --features llvm-backend -- --input hello.snap --emit-llvm

# Convert .ll to object file
llc -filetype=obj hello.ll -o hello.o

# Link into executable
clang hello.o -o hello

# Run
./hello
```
