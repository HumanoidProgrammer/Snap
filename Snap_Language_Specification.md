# Formal Specification: The Snap Programming Language
**Version:** 0.2-ALPHA (Defensive Update)
**Role:** Lead Programming Language Theorist & Systems Architect
**Objective:** Bridge the gap between Python's ergonomics and C's execution efficiency without sacrificing system safety.

---

## 1. Design Philosophy & Core Objectives
Snap is designed as a **statically typed, compiled language** that utilizes whitespace-significant indentation for block scoping. The primary goal is to eliminate the "abstraction tax" associated with dynamic languages while maintaining a low cognitive load for the developer.

**Core Tenets:**
*   **Zero-Cost Abstractions:** High-level constructs must compile down to machine code equivalent to hand-written C.
*   **Implicit Staticity:** The language is strictly typed, but utilizes aggressive type inference to mimic Python's feel.
*   **Deterministic Latency:** Memory management must be predictable; no non-deterministic "Stop-the-World" Garbage Collection (GC).
*   **Defensive Safety:** Performance must not come at the cost of undefined behavior. Safety is the default; risk is explicit.
*   **C-Transpilation-First:** The initial compiler targets C rather than LLVM directly. This provides instant access to mature optimizers (GCC, Clang), extensive platform support, and seamless C interop. LLVM becomes a later-stage backend for advanced optimization.

---

## 2. Formal Grammar (EBNF)
The following EBNF defines the structural skeleton of Snap. It adopts Python's indentation-based scoping, which is converted into `INDENT` and `DEDENT` tokens by the lexer before reaching the parser.

```ebnf
(* Program Structure *)
program         = { statement } ;
statement       = function_def | assignment | if_stmt | while_stmt | return_stmt | expr_stmt | unsafe_block | extern_decl ;

(* Definitions *)
function_def    = "def", identifier, [ type_hint ], "(", [ param_list ], ")", [ "->", type ], ":", newline, indented_block ;
param_list      = parameter, { ",", parameter } ;
parameter       = identifier, ":", type ;

(* Control Flow *)
if_stmt         = "if", expression, ":", newline, indented_block, [ "elif", expression, ":", newline, indented_block ], [ "else", ":", newline, indented_block ] ;
while_stmt      = "while", expression, ":", newline, indented_block ;
return_stmt     = "return", [ expression ], newline ;

(* Blocks & Indentation *)
indented_block  = INDENT, { statement }, DEDENT ;
unsafe_block    = "unsafe", ":", newline, indented_block ;

(* Assignments & Expressions *)
assignment      = identifier, [ ":", type ], "=", expression, newline ;
expr_stmt       = expression, newline ;

expression      = logical_or ;
logical_or      = logical_and, { "or", logical_and } ;
logical_and     = comparison, { "and", comparison } ;
comparison      = term, { ( "==" | "!=" | "<" | ">" | "<=" | ">=" ), term } ;
term            = factor, { ( "+" | "-" ), factor } ;
factor          = unary, { ( "*" | "/" | "//" | "%" ), unary } ;
unary           = [ ("-" | "not") ], primary ;
primary         = literal | identifier | call | "(" , expression, ")" ;

call            = identifier, "(", [ arg_list ], ")" ;
arg_list        = expression, { ",", expression } ;

(* Types & Literals *)
type            = primitive_type | list_type | dict_type | custom_type | optional_type | result_type ;
primitive_type  = "int" | "float" | "bool" | "str" | "void" | "dynamic" ;
list_type       = "list", "[", type, "]" ;
dict_type       = "dict", "[", type, ",", type, "]" ;
custom_type     = identifier ;
optional_type   = "Optional", "[", type, "]" ;
result_type     = "Result", "[", type, ",", type, "]" ;

identifier      = letter, { letter | digit | "_" } ;
literal         = integer | float | string | boolean ;
integer         = [ "-" ], digit, { digit } ;
float           = [ "-" ], digit, { digit }, ".", digit, { digit } ;
string          = '"', { any_char }, '"' | "'", { any_char }, "'" ;
boolean         = "True" | "False" ;

(* Extern / FFI *)
extern_decl     = "extern", "from", string, ":", newline, indented_block ;
                (* indented block contains function signatures to bind *)

(* Lexical tokens *)
INDENT          = indentation_increase ;
DEDENT          = indentation_decrease ;
newline         = "\n" ;
letter          = "a"..."z" | "A"..."Z" | "_" ;
digit           = "0"..."9" ;
```

---

## 3. The Type System: "Invisible Staticity"
To achieve C performance, Snap is **strictly statically typed**. It employs a **Global Type Inference (GTI)** system based on Hindley-Milner, extended with Flow-Sensitive Typing and Algebraic Data Types for safety.

### 3.1 Type Inference & Propagation
*   **Implicit Declaration:** Types are inferred from assigned literals or function return values. If `x = 5`, `x` is bound to `int`.
*   **Local vs. Global:** Public APIs require mandatory type hints to ensure binary compatibility and interface stability.
*   **Flow-Sensitive Refinement:** The compiler narrows types based on logic. Checking `if x is not None:` refines `Optional[T]` $\rightarrow$ `T` within that block.

### 3.2 Sum Types for Absolute Safety
Snap rejects the concept of "null pointers." Instead, it uses explicit sum types:
*   **`Optional[T]`**: Represents a value that may or may not exist. Developers *must* explicitly handle the empty case via pattern matching or flow-refinement before accessing the inner `T`.
*   **`Result[T, E]`**: Used for all fallible operations (I/O, parsing). This eliminates the performance cost of stack-unwinding exceptions and forces the developer to acknowledge potential failure at compile time.

### 3.3 Structural Typing (Traits)
Snap uses **Traits** for polymorphism. A function expecting a `Readable` trait accepts any structure implementing its methods, resolving to static dispatch where possible or vtables when dynamic.

### 3.4 Dynamic Escape Hatch
For scenarios where static typing is too rigid (e.g., heterogeneous collections, dynamic dispatch across plugin boundaries, rapid prototyping), Snap provides the `dynamic` type.

- **Runtime dispatch:** Values of type `dynamic` are boxed and dispatched at runtime.
- **Implicit boxing:** Assigning any value to a `dynamic` variable automatically boxes it.
- **Downcasting:** Accessing the underlying value requires an explicit cast or pattern match, which performs a runtime type check.
- **Performance:** `dynamic` carries a medium performance penalty (boxing overhead, runtime type checks). It is not intended for hot paths.
- **C-transpilation:** In the C backend, `dynamic` maps to `void*` plus a discriminant tag, or `any` when targeting higher-level intermediates.
- **Safety:** Low — runtime type errors cause panics. Prefer static types for production code.

```snap
(* Example: heterogeneous list via dynamic *)
items: list[dynamic] = [1, "hello", True]

(* Downcasting with match *)
match items[1]:
    case s: str => print("string: " + s)
    case i: int => print("int: " + str(i))
    case _ => print("unknown type")
```

---



## 4. Memory Management: Flexible Memory Model
Snap provides a **three-tier memory model** that lets developers choose the right trade-off between ergonomics, safety, and performance. No Garbage Collector is used at any tier.

### 4.1 Tier 1: Automatic Reference Counting (Default)
**No annotations required.** Every allocation is automatically reference-counted. Memory is freed when the reference count reaches zero.

- **Default mode:** All code uses ARC unless explicitly opted into another tier.
- **Deterministic deallocation:** Unlike a tracing GC, ARC frees memory immediately when the last reference is dropped — no stop-the-world pauses.
- **Cycle handling:** Weak references (`weak` annotation) break retain cycles. The compiler warns about potential cycles at compile time where possible.
- **Performance:** Low overhead — ref-count increments/decrements are cheap atomic operations. Suitable for most application code.
- **C-transpilation:** ARC maps to standard `retain`/`release` calls emitted by the C backend, compatible with manual retain-release conventions.

```snap
(* ARC is the default — no annotations needed *)
xs = [1, 2, 3]           (* ref-count = 1 *)
ys = xs                   (* ref-count = 2 *)
print(xs[0])              (* OK: both xs and ys are live *)
                          (* ref-count drops to 0 at scope exit; memory freed *)
```

### 4.2 Tier 2: Ownership Mode (opt-in with `owned`)
For performance-critical paths that cannot tolerate ARC overhead, developers opt into affine/linear ownership by annotating with `owned`. This moves memory management to compile time.

#### 4.2.1 Ownership and Borrowing (Affine Types)
- **Single Owner:** Every resource has one owner; memory is freed immediately upon scope exit.
- **Move Semantics:** Assignments move ownership by default for `owned` types.
- **Borrowing & Lifetimes:** The compiler enforces that no reference outlives its owner, preventing dangling pointers at compile time.

#### 4.2.2 Ownership Syntax
```snap
owned xs = [1, 2, 3]     (* opt-in to ownership mode: no ref-counting *)
ys = xs                   (* move: xs is invalidated *)
(* xs[0] would error: use after move *)
```

### 4.3 Tier 3: Unsafe Memory Access
For absolute peak performance (e.g., custom allocators, embedded targets), developers can drop all safety guarantees inside `unsafe` blocks. See Chunk 11 for details.

### 4.4 Region-Based Allocation (Arenas)
For complex data structures (graphs), Snap uses **Scoped Regions**:
- All objects in a `region()` are allocated contiguously and wiped in $O(1)$ time when the block ends.

### 4.5 The "Safe by Default" Guardrails
- **Deterministic Bounds Checking:** All array/slice accesses include implicit bounds checks. To prevent performance degradation, the compiler uses **Range Analysis** to remove redundant checks from loops.
- **The `unsafe` Escape Hatch:** For absolute peak performance (e.g., writing a custom allocator), developers can wrap code in an `unsafe` block. This disables bounds checking and lifetime validation for that specific section, shifting the burden of safety to the programmer.

---

## 5. Defensive Safety & Error Handling
Safety is integrated into the type system rather than handled as a runtime afterthought.

### 5.1 Integer Overflow Policy
*   **Safe Mode (Default):** Integer overflows trigger a controlled `Panic` at runtime.
*   **Fast Mode:** In `unsafe` blocks or via compiler flags, integers use wrap-around behavior (identical to C).
*   **Explicit Casting:** Narrowing casts (e.g., `int64` $\rightarrow$ `int32`) must be explicit and are checked for truncation in Safe mode.

### 5.2 Panic vs. Result
*   **Recoverable Errors**: Handled via `Result[T, E]`. This is the standard for "expected" failures.
*   **Unrecoverable Errors (Panics)**: Used for logic bugs (e.g., index out of bounds). A panic terminates the thread and prints a backtrace but does not allow the program to continue in an undefined state.

---

## 6. Compile-Time Efficiency
To minimize runtime CPU cycles, Snap shifts computation to the build phase.

### 6.1 Constant Evaluation (`const`)
Snap supports **Compile-Time Execution**. Expressions marked `const` are evaluated by the compiler. If a function is pure and its inputs are constants, the entire function call is replaced by its result in the final binary.

### 6.2 Zero-Cost Inlining
The compiler uses an aggressive inlining strategy for all standard library primitives and small functions to eliminate the overhead of stack frame creation.

---

## 7. Foreign Function Interface

Snap provides seamless C interop through `extern` blocks. This enables calling any C function, using C types, and including C headers directly from Snap source.

### 7.1 Extern Declarations
Function signatures declared inside an `extern from "header.h":` block are bound to the corresponding C symbols. The compiler generates the appropriate C declarations in the transpiled output and links against the specified header.

```ebnf
extern_decl     = "extern", "from", string, ":", newline, indented_block ;
                (* indented block contains function signatures to bind *)
```

```snap
extern from "stdio.h":
    def printf(fmt: &str, ...) -> int
    def putchar(c: int) -> int

extern from "stdlib.h":
    def malloc(size: int) -> *void
    def free(ptr: *void)
```

### 7.2 C ABI Compatibility
- All Snap primitives (`int`, `float`, `bool`, `str`) map to their C equivalents (`int32_t`/`int64_t`, `double`, `_Bool`, `char*`).
- `dynamic` values are passed as a struct with a type tag and `void*` payload.
- `owned` types use move semantics across the boundary; the caller is responsible for cleanup.
- The C backend emits code that is ABI-compatible with the target platform's C calling convention.

### 7.3 Auto-Binding of C Headers
The compiler can parse (a subset of) C header files to auto-generate Snap bindings:
- `#define` constants become `const` declarations.
- Function prototypes become `extern` declarations.
- `struct` and `typedef` definitions become Snap type aliases or opaque types.
- This is implemented via a lightweight C header parser in the compiler toolchain.

### 7.4 Safety and FFI
- Calls to `extern` functions are treated as `unsafe` by default — the compiler cannot verify the memory safety of C code.
- Wrapping an extern call in a safe Snap function with preconditions restores safety guarantees.
- Pointers returned from C are wrapped in `Optional[*T]` when they can be null.

---

## 8. Theoretical Summary Table

| Feature | Python Approach | Snap approach | C-equivalent Performance? | Safety Level |
| :--- | :--- | :--- | :--- | :--- |
| **Typing** | Dynamic / Optional | Static w/ GTI Inference | Yes | High (Static) |
| **Nulls** | `None` anywhere | `Optional[T]` Sum Type | Yes | Absolute (No Nulls) |
| **Errors** | Exceptions (Slow) | `Result[T, E]` (Flat) | Yes | High (Forced) |
| **Memory** | Ref Counting + GC | ARC / Ownership / Unsafe (3-tier) | Performance tier depends on memory model chosen (ARC vs Ownership) | High (ARC default) / Medium (Ownership) / Low (Unsafe) |
| **Layout** | Boxed Objects | Flat Data Layouts | Yes | Medium (Safe-by-default) |
| **Bounds** | Runtime check | Range Analysis $\rightarrow$ IR | Yes | High (Prevent Buffer Overflow) |
| **Logic** | Runtime Eval | `const` Compile-time Eval | Yes | N/A |
| **Dynamic** | `Any` / duck typing | `dynamic` type (boxed, runtime dispatch) | Medium (boxing overhead) | Low (runtime type errors) |

---

## 9. Chunked Implementation Guide

This section breaks the Snap compiler implementation into 12 ordered chunks. Each chunk builds on the previous one, adding a layer of the language. For each chunk we specify:
- Which EBNF grammar productions to implement
- Which type system features to activate
- Which memory management features to engage
- Concrete validation tests (Snap source code that MUST compile, and code that MUST fail)
- How the chunk maps to the compilation pipeline (Lexing -> Parsing -> Type Checking / Inference -> IR Gen -> Optimization -> C Emitter -> [later] LLVM Code Gen)

---

### Chunk 1: Literals and Arithmetic Expressions (No Types, Just Eval)

**Goal:** A minimal expression evaluator / compiler that handles literal values and arithmetic.

**Grammar to implement:**
```
expression      = logical_or ;
logical_or      = logical_and, { "or", logical_and } ;
logical_and     = comparison, { "and", comparison } ;
comparison      = term, { ( "==" | "!=" | "<" | ">" | "<=" | ">=" ), term } ;
term            = factor, { ( "+" | "-" ), factor } ;
factor          = unary, { ( "*" | "/" | "//" | "%" ), unary } ;
unary           = [ ("-" | "not") ], primary ;
primary         = literal | "(" , expression, ")" ;
literal         = integer | float | string | boolean ;
integer         = [ "-" ], digit, { digit } ;
float           = [ "-" ], digit, { digit }, ".", digit, { digit } ;
string          = '"', { any_char }, '"' | "'", { any_char }, "'" ;
boolean         = "True" | "False" ;
```

**Type system features:** None. All values are dynamically evaluated at compile-time or printed at runtime. No type checking.

**Memory management features:** None. No variables, no heap allocations.

**Pipeline mapping:**
1. **Lexer:** Tokenize literals (INTEGER, FLOAT, STRING, BOOLEAN), operators (PLUS, MINUS, STAR, SLASH, DSLASH, PERCENT, EQEQ, BANGEQ, LT, GT, LE, GE, AND, OR, NOT, LPAREN, RPAREN), and whitespace/newlines.
2. **Parser:** Build AST nodes: `LiteralInt`, `LiteralFloat`, `LiteralString`, `LiteralBool`, `BinaryOp`, `UnaryOp`.
3. **Type Checking:** SKIP (no types yet).
4. **IR Gen:** Lower binary/unary ops to simple three-address code or direct evaluation.
5. **Optimization:** Constant folding (e.g., `2 + 3` -> `5`).
6. **C Emitter:** Emit C code that evaluates the expression and prints the result (REPL-style). The generated C is compiled with GCC/Clang to produce the final binary.

**Validation tests — MUST COMPILE and produce correct output:**
```snap
42
```
```snap
3.14
```
```snap
"hello, world"
```
```snap
True
```
```snap
2 + 3 * 4
```
```snap
(2 + 3) * 4
```
```snap
10 / 3
```
```snap
10 // 3
```
```snap
10 % 3
```
```snap
-5
```
```snap
not True
```
```snap
2 + 2 == 4
```
```snap
3 > 5 or 2 < 4
```

**Validation tests — MUST FAIL (parse or runtime error):**
```snap
2 + * 3        (* Syntax error: dangling operator *)
```
```snap
(2 + 3         (* Syntax error: unmatched paren *)
```

---

### Chunk 2: Variables and Simple Type Inference (int, float, bool)

**Goal:** Introduce identifiers, simple variable declarations with inferred or annotated types, and assignment.

**Grammar additions:**
```
statement       = assignment | expr_stmt ;
assignment      = identifier, [ ":", type ], "=", expression, newline ;
expr_stmt       = expression, newline ;
identifier      = letter, { letter | digit | "_" } ;
primary         = literal | identifier | "(" , expression, ")" ;

primitive_type  = "int" | "float" | "bool" | "str" | "void" ;
type            = primitive_type ;
```

**Type system features:**
- Simple type inference: literal `5` has type `int`, `3.14` has type `float`, `True` has type `bool`, `"hi"` has type `str`.
- Type annotation syntax `x: int = 5` (checked against inferred type).
- Type mismatch errors on assignment.
- No Hindley-Milner yet: variables must be initialized on declaration; type is inferred from initializer.

**Memory management features:** Simple stack allocation for local variables. No heap, no references.

**Pipeline mapping:**
1. **Lexer:** Add COLON, EQ tokens. Recognize `int`, `float`, `bool`, `str`, `void` as keyword tokens.
2. **Parser:** Add `Assignment` AST node with optional type annotation. Add `Identifier` to primary.
3. **Type Checking:** Build a symbol table (mapping identifier -> type). On assignment, infer type from RHS and check against annotation if present. Unify types across uses.
4. **IR Gen:** Allocate stack slots. Emit load/store.
5. **Optimization:** Constant propagation, dead store elimination.
6. **C Emitter:** Emit C variable declarations and load/store operations. Variables map to C local variables; the C compiler handles register allocation.

**Validation tests — MUST COMPILE:**
```snap
x = 5
```
```snap
x: int = 5
```
```snap
x = 5
y = x + 3
```
```snap
x = True
y = x and False
```
```snap
x = 3.14
y = x * 2.0
```
```snap
name = "Snap"
greeting = name + " lang"
```

**Validation tests — MUST FAIL:**
```snap
x = 5
y = x + True    (* Type error: int + bool *)
```
```snap
x: int = True   (* Type error: annotation says int, literal is bool *)
```
```snap
x = 5
x = "hello"     (* Type error: reassigning str to int variable *)
```

---

### Chunk 3: Control Flow (if/while)

**Goal:** Add conditional branching and looping.

**Grammar additions:**
```
statement       = assignment | if_stmt | while_stmt | expr_stmt ;
if_stmt         = "if", expression, ":", newline, indented_block, [ "elif", expression, ":", newline, indented_block ], [ "else", ":", newline, indented_block ] ;
while_stmt      = "while", expression, ":", newline, indented_block ;
indented_block  = INDENT, { statement }, DEDENT ;
```

**Type system features:**
- Boolean condition validation: the condition expression must be of type `bool`.
- Both branches of if/else must be type-compatible if the if/while is used as an expression (future). For now, statements only — no type unification required.

**Memory management features:** None new. Variables allocated in scoped stack frames. Variables declared inside a block are scoped to that block.

**Pipeline mapping:**
1. **Lexer:** Add INDENT/DEDENT via indentation preprocessor. Add keywords `if`, `elif`, `else`, `while`.
2. **Parser:** Build `If` (with optional elif/else) and `While` AST nodes. Handle INDENT/DEDENT for block nesting.
3. **Type Checking:** Check that condition expression is `bool`. Manage scoped symbol tables (enter/exit block).
4. **IR Gen:** Emit conditional branches and loop back-edges (e.g., `br`, `br_if`).
5. **Optimization:** Loop invariant hoisting, dead branch elimination.
6. **C Emitter:** Emit C if/while statements with labels and gotos for control flow. The C compiler optimizes the final jump layout.

**Validation tests — MUST COMPILE:**
```snap
x = 10
if x > 5:
    y = 1
else:
    y = 0
```
```snap
x = 0
while x < 10:
    x = x + 1
```
```snap
x = 3
if x == 1:
    y = 10
elif x == 2:
    y = 20
elif x == 3:
    y = 30
else:
    y = 0
```
```snap
x = 5
if x > 0:
    y = 1
```
```snap
n = 5
fact = 1
while n > 0:
    fact = fact * n
    n = n - 1
```

**Validation tests — MUST FAIL:**
```snap
if 42:           (* Type error: condition must be bool *)
    y = 1
```
```snap
x = 5
if x > 0:
    y = 1
z = y            (* Error: y not defined in this scope *)
```

---

### Chunk 4: Functions (def, params, return)

**Goal:** Add function definition, calls, parameters, and return values.

**Grammar additions:**
```
statement       = function_def | assignment | if_stmt | while_stmt | return_stmt | expr_stmt ;
function_def    = "def", identifier, [ type_hint ], "(", [ param_list ], ")", [ "->", type ], ":", newline, indented_block ;
param_list      = parameter, { ",", parameter } ;
parameter       = identifier, ":", type ;
return_stmt     = "return", [ expression ], newline ;
call            = identifier, "(", [ arg_list ], ")" ;
arg_list        = expression, { ",", expression } ;
```

**Type system features:**
- Function type synthesis: `fn(int, float) -> bool` synthesized from signature.
- Parameter type annotations are mandatory. Return type annotation is optional; inferred if absent.
- Type checking of call arguments against parameter types.
- Return type checking: actual return expression must unify with declared return type.
- No closures or higher-order functions yet (no first-class function types).

**Memory management features:** Call stack frames allocated on entry / deallocated on exit. Simple pass-by-value semantics (copy for primitives).

**Pipeline mapping:**
1. **Lexer:** Add `def`, `return` keywords, ARROW `->`.
2. **Parser:** Build `FunctionDef` (name, params, return_type, body), `Return`, `Call` AST nodes.
3. **Type Checking:** Build function symbol table. Check return paths to ensure all branches return a value (if return type is non-void). Check call arity and argument types.
4. **IR Gen:** Emit function prologue/epilogue. Generate call instructions.
5. **Optimization:** Inlining for small functions.
6. **C Emitter:** Emit ABI-compliant C function definitions and calls. Snap functions become C functions; the C compiler handles calling convention details.

**Validation tests — MUST COMPILE:**
```snap
def add(x: int, y: int) -> int:
    return x + y

result = add(3, 4)
```
```snap
def greet(name: str):
    print("Hello " + name)   (* assume print built-in for testing *)
```
```snap
def fact(n: int) -> int:
    if n <= 1:
        return 1
    else:
        return n * fact(n - 1)

f = fact(5)
```
```snap
def identity(x: int) -> int:
    return x
```
```snap
def mul(a: float, b: float) -> float:
    return a * b
```

**Validation tests — MUST FAIL:**
```snap
def f(x: int) -> int:
    return "hello"           (* Type error: expected int, got str *)
```
```snap
def f(x: int) -> int:
    y = x + 1                (* Missing return in non-void function *)
```
```snap
def f(x: int, y: str) -> int:
    return x + y             (* Type error: int + str *)
```
```snap
f(1)                         (* Error: unknown function f *)
```
```snap
def f(x: int):               (* OK: no return needed for void *)
    y = x + 1
return y                     (* Error: return outside function *)
```

---

### Chunk 5: Type System Core (Hindley-Milner Basics)

**Goal:** Implement a full Hindley-Milner type inference engine with parametric polymorphism (let-polymorphism).

**Grammar additions:**
```
type            = primitive_type | custom_type ;
custom_type     = identifier ;
```
(Type variables emerge implicitly from inference, not from syntax at this stage.)

**Type system features:**
- Full HM unification with generalization at `let` (non-function) bindings.
- Parametric polymorphism: `def id(x): return x` infers type `forall a. fn(a) -> a`.
- Type variable management: fresh variable generation, substitution, occurs check.
- Implicit type annotations become optional for function parameters (can be inferred from usage).

**Memory management features:** None new. Still purely stack-based.

**Pipeline mapping:**
1. **Lexer:** No changes (types come from existing tokens).
2. **Parser:** No changes.
3. **Type Checking:** Replace simple inference with HM algorithm W or J. Implement: type variable generation, unification, generalization, instantiation.
4. **IR Gen:** Monomorphization: generate specialized copies of polymorphic functions for each concrete type used.
5. **Optimization:** Monomorphization enables better inlining and specialization.
6. **C Emitter:** Emit monomorphized C functions — one specialized copy per concrete type instantiation. The C compiler handles further optimization per specialization.

**Validation tests — MUST COMPILE:**
```snap
def id(x):
    return x

a = id(5)            (* a: int *)
b = id(True)         (* b: bool *)
c = id("hello")      (* c: str *)
```
```snap
def apply(f, x):
    return f(x)

def double(n: int) -> int:
    return n * 2

result = apply(double, 5)
```
```snap
def pair(a, b):
    return (a, b)     (* Will need tuple syntax or just conceptual *)

(* For testing without tuples: *)
def const(x, y):
    return x

first = const(42, True)
```
```snap
def compose(f, g, x):
    return f(g(x))

def inc(n: int) -> int:
    return n + 1

result = compose(inc, inc, 5)
```

**Validation tests — MUST FAIL:**
```snap
def id(x):
    return x

a = id(5)
b = id("hi")
c = a + b            (* Type error: int + str (monomorphized a is int, b is str) *)
```
```snap
def bad(x):
    return x + 1      (* Error: can't infer type of x (needs to constrain x) *)
                      (* Actually this CAN work if x is unified with int via + 1 *)
```
```snap
def self(x):
    return x(x)       (* Occurs check error: infinite type *)
```

---

### Chunk 6: Compound Types (list, dict)

**Goal:** Add homogeneous lists and heterogeneous dictionaries.

**Grammar additions:**
```
type            = primitive_type | list_type | dict_type | custom_type ;
list_type       = "list", "[", type, "]" ;
dict_type       = "dict", "[", type, ",", type, "]" ;
```
New expression forms (syntax options — chosen syntax is approximate):
```
primary         = literal | identifier | call | "(", expression, ")"
                | list_literal | dict_literal | index_expr ;
list_literal    = "[", [ arg_list ], "]" ;
dict_literal    = "{", [ dict_entry, { ",", dict_entry } ], "}" ;
dict_entry      = expression, ":", expression ;
index_expr      = primary, "[", expression, "]" ;
```

**Type system features:**
- `list[T]` is a homogeneous list type with inference: `[1, 2, 3]` infers `list[int]`.
- `dict[K, V]` infers from literal entries.
- Index expression `xs[i]` returns element type `T` for `list[T]`.
- HM handles polymorphism of collection operations.
- Type mismatches within a list literal are errors.

**Memory management features:** Heap allocation for list/dict backing store. Simple malloc/free per allocation. Reference counting or bump-allocator for regions (basic). No borrow checking yet — ownership moves by default.

**Pipeline mapping:**
1. **Lexer:** Add LBRACKET, RBRACKET, LBRACE, RBRACE tokens.
2. **Parser:** Add `ListLiteral`, `DictLiteral`, `Index` AST nodes.
3. **Type Checking:** Unify element types in list literals. Check key/value types in dict literals. Index type must be `int` for lists (or compatible).
4. **IR Gen:** Emit heap allocation (malloc), store elements, emit bounds-checking code for index access.
5. **Optimization:** Bounds check elimination via range analysis. Escape analysis for stack allocation of non-escaping lists.
6. **C Emitter:** Emit C malloc/free calls with bounds check conditionals. Heap allocations map to C standard library functions; bounds checks emit if-guards that panic at runtime.

**Validation tests — MUST COMPILE:**
```snap
xs = [1, 2, 3]
ys = ["a", "b", "c"]
```
```snap
xs = [1, 2, 3]
first = xs[0]
```
```snap
d = {"key": 10, "val": 20}
v = d["key"]
```
```snap
def sum(xs: list[int]) -> int:
    i = 0
    total = 0
    while i < len(xs):     (* assume len built-in *)
        total = total + xs[i]
        i = i + 1
    return total

nums = [1, 2, 3, 4, 5]
s = sum(nums)
```
```snap
matrix = [[1, 2], [3, 4], [5, 6]]
```

**Validation tests — MUST FAIL:**
```snap
xs = [1, "hello", True]   (* Type error: list elements must be homogeneous *)
```
```snap
xs = [1, 2, 3]
x = xs[10]                (* Runtime panic: index out of bounds *)
```
```snap
d = {1: "a", "b": 2}     (* Type error: dict key types must be consistent *)
```
```snap
xs = [1, 2, 3]
xs[0] = "hello"           (* Type error: expected int, got str *)
```

---

### Chunk 7: Ownership and Borrowing (Moves, Borrows)

**Goal:** Implement the affine/linear type system: move semantics by default, borrowing with `&` syntax, copy semantics for primitives.

**Grammar additions:**
```
primary         = literal | identifier | call | "(", expression, ")"
                | list_literal | dict_literal | index_expr | borrowed_expr ;
borrowed_expr   = "&", primary ;   (* immutable borrow *)
                | "&mut", primary ; (* mutable borrow *)
```
New operators for dereferencing (implicit or explicit):
```
primary         = ... | "*", primary ;
```

**Type system features:**
- **Affine types:** Every variable is consumed at most once. Use after move is a compile error.
- **Copy types:** `int`, `float`, `bool`, `str` are `Copy` and do not move.
- **Borrow types:** `&T` (shared reference) and `&mut T` (exclusive reference).
- **Borrow checking rules:**
  - At any time, you can have either one mutable reference OR any number of immutable references.
  - A reference must not outlive its referent.
  - Mutating through an `&mut` reference is allowed; reading through `&` is allowed.
- Moves invalidate the source variable for non-Copy types.

**Memory management features:** Insert `free` calls at the point of last use (lifetime markers). Move analysis determines when to drop values. Borrow checker validates alias constraints.

**Pipeline mapping:**
1. **Lexer:** Add AMPERSAND, STAR, keyword `mut`.
2. **Parser:** Add `Borrow` (immutable/mutable), `Deref` AST nodes.
3. **Type Checking:** Extend type checker with reference types and borrow-checking rules. Implement move semantics tracking (live-variable analysis). Ensure no use-after-move.
4. **IR Gen:** Insert lifetime.start / lifetime.end markers. Pass-by-reference for non-Copy types.
5. **Optimization:** Remove unnecessary moves. Elide dead drops.
6. **C Emitter:** Emit retain/release calls for ARC types; emit free calls on scope exit for `owned` non-Copy types. The C compiler handles the final deallocation code.

**Validation tests — MUST COMPILE:**
```snap
x = 5
y = x               (* int is Copy, both x and y remain valid *)
```
```snap
xs = [1, 2, 3]
ys = xs             (* move: xs is now invalid, ys owns the data *)
```
```snap
xs = [1, 2, 3]
r = &xs             (* immutable borrow *)
first = r[0]
```
```snap
xs = [1, 2, 3]
r = &mut xs         (* mutable borrow *)
r[0] = 99
```
```snap
def first(xs: &list[int]) -> int:
    return xs[0]

nums = [1, 2, 3]
f = first(&nums)    (* borrowing, not moving *)
```

**Validation tests — MUST FAIL:**
```snap
xs = [1, 2, 3]
ys = xs
z = xs[0]           (* Error: use after move *)
```
```snap
xs = [1, 2, 3]
r1 = &xs
r2 = &mut xs        (* Error: cannot borrow as mutable while immutable borrow exists *)
```
```snap
xs = [1, 2, 3]
r = &xs
xs[0] = 99          (* Error: cannot mutate xs while it is borrowed *)
```
```snap
def dangle() -> &int:
    x = 5
    return &x       (* Error: returning reference to local variable *)
```
```snap
xs = [1, 2, 3]
r1 = &mut xs
r2 = &mut xs        (* Error: cannot have two mutable references *)
```

---

### Chunk 8: Lifetimes and Regions

**Goal:** Formalize lifetime annotations (like Rust's `'a`), region-based allocation, and ensure no reference outlives its source.

**Grammar additions:**
```
type            = primitive_type | list_type | dict_type | custom_type | optional_type | result_type
                | ref_type ;
ref_type        = "&", [ lifetime ], type | "&mut", [ lifetime ], type ;
lifetime        = "'", identifier ;
parameter       = identifier, ":", type | identifier, ":", type, ",", lifetime ;
function_def    = "def", identifier, [ type_hint ], [ "<", lifetime, { ",", lifetime }, ">" ], "(", [ param_list ], ")", [ "->", type ], ":", newline, indented_block ;
```
Region block syntax:
```
statement       = ... | region_block ;
region_block    = "region", "<", identifier, ">", ":", newline, indented_block ;
```

**Type system features:**
- Lifetime variables and constraints: `'a: 'b` (lifetime `'a` outlives `'b`).
- Lifetime inference: compiler infers minimal lifetimes automatically.
- Explicit lifetime annotations on function signatures when elision cannot determine them.
- Region-based allocation: objects allocated in a `region` are freed when the region exits (arenas).

**Memory management features:**
- Bump-allocator regions. Allocations inside `region<'r>` use the region's arena.
- When the region block exits, all memory is freed in O(1).
- Region analysis: compiler verifies no references escape the region.

**Pipeline mapping:**
1. **Lexer:** Add TICK, REGION keyword.
2. **Parser:** Add `RefType` with optional lifetime, `Region` AST node.
3. **Type Checking:** Add lifetime inference and checking. Validate region constraints — references must not outlive their region.
4. **IR Gen:** Parameterize allocations with region pointer. Emit region enter/exit.
5. **Optimization:** Lifetime shortening, region size estimation.
6. **C Emitter:** Emit C arena allocator enter/exit calls. Bump-allocate within region frame; the C compiler optimizes memory layout.

**Validation tests — MUST COMPILE:**
```snap
def first<'a>(xs: &'a list[int]) -> &'a int:
    return &xs[0]

nums = [1, 2, 3]
f = first(&nums)
```
```snap
region<'r>:
    xs = [1, 2, 3]          (* allocated in region 'r *)
    r = &xs[0]
    print(r)                (* OK: reference used within region *)
```
```snap
def longest<'a>(x: &'a str, y: &'a str) -> &'a str:
    if len(x) > len(y):
        return x
    else:
        return y

a = "hello"
b = "world"
c = longest(&a, &b)
```

**Validation tests — MUST FAIL:**
```snap
region<'r>:
    xs = [1, 2, 3]
    r = &xs[0]
r[0]                        (* Error: use after region exit *)
```
```snap
def bad<'a>(x: &'a int) -> &'a int:
    y = 5
    return &y               (* Error: &y has shorter lifetime than 'a *)
```
```snap
def dangling<'a>(x: &'a int) -> &int:
    return x                (* Error: missing lifetime annotation *)
```

---

### Chunk 9: Traits and Structural Typing

**Goal:** Implement trait definitions, implementations, and trait-bounded polymorphism with static dispatch.

**Grammar additions:**
```
statement       = ... | trait_def | impl_def ;
trait_def       = "trait", identifier, ":", newline, indented_block ;
                (* indented block contains method signatures: identifier "(", [ param_list ], ")", [ "->", type ] *)
impl_def        = "impl", identifier, "for", type, ":", newline, indented_block ;
                (* indented block contains method definitions *)
type            = ... | impl_trait_type ;
impl_trait_type = "impl", identifier ;   (* trait bound syntax *)
```

**Type system features:**
- Traits define a set of method signatures.
- Implementations `impl Trait for Type` provide method bodies.
- Trait bounds: `def foo(x: impl Eq)` accepts any type that implements `Eq`.
- Static dispatch: monomorphization creates specialized versions.
- Structural typing: if a type has all the methods of a trait, it structurally satisfies the trait (duck typing at compile time).
- Trait coherence: orphan rule (at least one of trait or type is local).

**Memory management features:** Trait objects (dynamic dispatch) require vtable pointers. For this chunk we focus on static dispatch only; dynamic dispatch with `dyn Trait` is deferred.

**Pipeline mapping:**
1. **Lexer:** Add `trait`, `impl`, `for`, `dyn` keywords.
2. **Parser:** Add `TraitDef`, `ImplDef`, `TraitBound` AST nodes.
3. **Type Checking:** Build trait hierarchy. Check impls satisfy trait signatures. Monomorphize trait-bounded functions.
4. **IR Gen:** Generate specialized code for each type/trait combination.
5. **Optimization:** Devirtualization, inlining through trait methods.
6. **C Emitter:** Emit C vtables for dynamic dispatch; emit monomorphized C functions for static dispatch. Trait objects generate struct-with-vtable-pointer patterns.

**Validation tests — MUST COMPILE:**
```snap
trait Eq:
    def equals(self: &Self, other: &Self) -> bool

impl Eq for int:
    def equals(self: &int, other: &int) -> bool:
        return self == other   (* or *self == *other with deref *)

def contains(elem: impl Eq, xs: &list[impl Eq]) -> bool:
    i = 0
    while i < len(xs):
        if elem.equals(&xs[i]):
            return True
        i = i + 1
    return False

nums = [1, 2, 3]
result = contains(2, &nums)
```
```snap
trait Show:
    def show(self: &Self) -> str

impl Show for int:
    def show(self: &int) -> str:
        return int_to_str(*self)   (* assume built-in *)

def print_all(xs: &list[impl Show]):
    i = 0
    while i < len(xs):
        print(xs[i].show())
        i = i + 1
```

**Validation tests — MUST FAIL:**
```snap
trait Eq:
    def equals(self: &Self, other: &Self) -> bool

def is_same(x: impl Eq, y: impl Eq):
    return x.equals(&y)     (* Error: x and y might be different types *)

def bad(x: impl BadTrait):
    pass                    (* Error: BadTrait not defined *)
```
```snap
trait Foo:
    def bar(self) -> int

def call_bar(x: impl Foo) -> int:
    return x.bar()

call_bar(42)                (* Error: int does not implement Foo *)
```

---

### Chunk 10: Optional/Result Types and Error Handling

**Goal:** Implement `Optional[T]` and `Result[T, E]` sum types with pattern matching / flow-sensitive refinement.

**Grammar additions:**
```
type            = ... | optional_type | result_type ;
optional_type   = "Optional", "[", type, "]" ;
result_type     = "Result", "[", type, ",", type, "]" ;
primary         = ... | "None" | "Some", "(", expression, ")" | "Ok", "(", expression, ")" | "Err", "(", expression, ")"
                | match_expr ;
match_expr      = "match", expression, ":", newline, indented_block ;
                (* indented block contains: pattern "=>", expression, newline *)
pattern         = "None" | "Some", "(", pattern_var, ")" | "Ok", "(", pattern_var, ")" | "Err", "(", pattern_var, ")" | identifier ;
```

**Type system features:**
- `Optional[T]` is a sum type with variants `Some(T)` and `None`.
- `Result[T, E]` is a sum type with variants `Ok(T)` and `Err(E)`.
- Flow-sensitive type narrowing: after `if x is not None:`, `x` is refined to `T` in the then-block.
- Pattern matching with exhaustiveness checking: all variants must be covered.
- `?` operator (like Rust's `?`) for early propagation of errors: `val = fallible()?` unwraps `Ok` or returns `Err` early.

**Memory management features:** Destructive moves during pattern matching. No extra allocation overhead beyond the sum type discriminant + payload layout.

**Pipeline mapping:**
1. **Lexer:** Add `None`, `Some`, `Ok`, `Err`, `match`, `is`, FATARROW `=>`, QUESTION `?`.
2. **Parser:** Add `Optional`/`Result` type AST, `Match` expression, pattern AST nodes.
3. **Type Checking:** Implement exhaustiveness checking. Flow-sensitive type narrowing in if/while/match. Check that `?` is used only in functions returning `Result`.
4. **IR Gen:** Sum type layout: discriminant tag + union of payload sizes. Tag check on match.
5. **Optimization:** Branch folding for known-variant values.
6. **C Emitter:** Emit C tagged unions (discriminant + union payload). Match expressions become switch-on-tag with payload extraction.

**Validation tests — MUST COMPILE:**
```snap
def divide(a: int, b: int) -> Result[int, str]:
    if b == 0:
        return Err("division by zero")
    else:
        return Ok(a // b)

result = divide(10, 2)
match result:
    Ok(val) => print(val)
    Err(msg) => print(msg)
```
```snap
def find(xs: &list[int], target: int) -> Optional[int]:
    i = 0
    while i < len(xs):
        if xs[i] == target:
            return Some(i)
        i = i + 1
    return None

idx = find(&[1, 2, 3], 2)
if idx is not None:
    print(idx + 1)          (* idx refined to int in this block *)
```
```snap
def safe_div(a: int, b: int) -> Result[int, str]:
    if b == 0:
        return Err("div by zero")
    return Ok(a // b)

def compute() -> Result[int, str]:
    x = safe_div(10, 2)?    (* unwrap Ok or early return Err *)
    y = safe_div(x, 3)?
    return Ok(y + 1)
```

**Validation tests — MUST FAIL:**
```snap
def find(xs: &list[int], target: int) -> Optional[int]:
    i = 0
    while i < len(xs):
        if xs[i] == target:
            return Some(i)
        i = i + 1
    return None

val = find(&[1, 2, 3], 2)
print(val + 1)              (* Error: cannot add int and Optional[int]; must unwrap *)
```
```snap
def divide(a: int, b: int) -> Result[int, str]:
    return Ok(a // b)

match divide(10, 0):
    Ok(val) => print(val)
                            (* Error: non-exhaustive match; missing Err case *)
```
```snap
def f() -> int:
    x = safe_div(10, 2)?     (* Error: ? used in non-Result-returning function *)
    return x
```

---

### Chunk 11: Unsafe Blocks and Escape Hatches

**Goal:** Implement `unsafe` blocks that disable borrow checking, bounds checking, and lifetime validation for performance-critical sections.

**Grammar additions:**
```
statement       = ... | unsafe_block ;
unsafe_block    = "unsafe", ":", newline, indented_block ;
```

**Type system features:**
- Inside `unsafe` blocks, the borrow checker is disabled for the enclosed code.
- Raw pointers `*const T` and `*mut T` become available (not subject to borrow rules).
- Integer overflow wraps instead of panicking (configurable).
- Bounds checking on index operations is removed.
- The type system still applies (no type confusion), but memory safety is no longer guaranteed.
- The function containing an `unsafe` block is itself marked as `unsafe` to call.

**Memory management features:**
- Manual pointer arithmetic allowed.
- No automatic lifetime enforcement.
- No bounds checks on list/dict index.
- Developer assumes responsibility for correctness.

**Pipeline mapping:**
1. **Lexer:** Add `unsafe` keyword (already in grammar).
2. **Parser:** Add `UnsafeBlock` AST node.
3. **Type Checking:** Bypass borrow checking inside the block. Still perform type checking. Propagate `unsafe` to enclosing function signature.
4. **IR Gen:** Omit bounds check instructions for index operations inside block. Use wrapping arithmetic.
5. **Optimization:** Potentially more aggressive optimizations (e.g., reorder memory operations).
6. **LLVM Code Gen:** Emit raw pointer operations without safety wrappers. This chunk targets LLVM IR directly for fine-grained control over memory operations.

**Validation tests — MUST COMPILE:**
```snap
unsafe:
    x = 2147483647 + 1        (* wrapping arithmetic, not panic *)
```
```snap
def fast_sum(xs: &list[int]) -> int:
    total = 0
    unsafe:
        i = 0
        while i < len(xs):
            total = total + xs[i]   (* no bounds check *)
            i = i + 1
    return total
```
```snap
def unsafe_ptr_arithmetic() -> int:
    unsafe:
        xs = [1, 2, 3]
        p: *const int = &xs[0]
        return *(p + 1)              (* pointer arithmetic, returns 2 *)
```

**Validation tests — MUST FAIL:**
```snap
def not_marked_unsafe():
    unsafe:                         (* Error: function calling unsafe must be marked unsafe *)
        x = 5
```
```snap
def evil() -> &int:
    unsafe:
        x = 5
        return &x                   (* technically allowed in unsafe, but unsafe fn signature *)
```
```snap
x = 5
r = &x
unsafe:
    *(&mut x) = 10                  (* unsafely mutating through immutable ref — allowed but dangerous *)
```

---

### Chunk 12: Compile-Time Evaluation (const)

**Goal:** Implement `const` expressions and functions that are evaluated at compile time, with the result embedded in the binary.

**Grammar additions:**
```
statement       = ... | const_decl ;
const_decl      = "const", identifier, [ ":", type ], "=", expression, newline ;
                (* or: "const", function_def  for const fn *)
function_def    = "const", "def", identifier, ... ;
```

**Type system features:**
- `const` items are evaluated at compile time. They must be pure (no side effects, no I/O, no heap allocation).
- `const fn` functions can be called at compile time if all arguments are const; otherwise they fall back to runtime.
- Type checking of const expressions happens at compile time; errors are caught during compilation.
- Interpreter mode: the compiler includes a simple evaluator for const expressions.

**Memory management features:** Const evaluation uses the compiler's interpreter; no runtime memory management involved. Heap-allocated constants are embedded as static data in the binary.

**Pipeline mapping:**
1. **Lexer:** Add `const` keyword.
2. **Parser:** Add `ConstDecl` AST node.
3. **Type Checking:** Check const expression purity. Reject non-const operations (e.g., I/O, runtime allocation).
4. **IR Gen:** Evaluate const expressions during compilation. Embed result as literal in the IR. For const fn, store the pre-evaluated result.
5. **Optimization:** Constant folding and propagation from const declarations.
6. **LLVM Code Gen:** Embed as static data or immediate values via LLVM IR. Constant data is placed in the read-only data section of the generated object file.

**Validation tests — MUST COMPILE:**
```snap
const MAX_SIZE: int = 1024
const NAME: str = "Snap"
```
```snap
const def square(n: int) -> int:
    return n * n

const RESULT: int = square(12)   (* 144 computed at compile time *)
```
```snap
const SIZE: int = 1024
buf: list[int] = [0] * SIZE      (* array initialized at compile time *)
```
```snap
const PI: float = 3.14159
const TAU: float = PI * 2.0      (* compile-time expression evaluation *)
```
```snap
const def fib(n: int) -> int:
    if n <= 1:
        return n
    else:
        return fib(n - 1) + fib(n - 2)

const FIB10: int = fib(10)       (* 55 computed at compile time *)
```

**Validation tests — MUST FAIL:**
```snap
const x: int = y + 1             (* Error: unknown identifier y in const context *)
```
```snap
const def bad(n: int) -> int:
    print(n)                     (* Error: I/O is not allowed in const fn *)
    return n
```
```snap
const xs: list[int] = [1, 2, 3]
xs[0] = 99                       (* Error: cannot mutate const *)
```
```snap
const def read_file(path: str) -> str:
    return read(path)            (* Error: I/O not allowed in const fn *)
```

---

## 10. Four-Stage Delivery Framework

The 12 implementation chunks are organized into 4 stages that align with the compiler's evolution from a C-transpiler prototype to a fully optimizing native backend. Each stage delivers a usable compiler with increasing capability.

### Stage 1 (S1): Snap → C Transpiler — Chunks 1-4

**Goal:** A working Snap-to-C transpiler supporting literals, variables, control flow, and functions.

| Chunk | Deliverable | C Emitter Status |
| :--- | :--- | :--- |
| 1 | Literals & arithmetic expressions | C code printing results |
| 2 | Variables & simple type inference | C local variables with types |
| 3 | Control flow (if/while) | C if/while/goto/label |
| 4 | Functions (def, params, return) | C function definitions & calls |

**Key features active:** ARC memory model (default), `dynamic` type escape hatch, `extern` FFI blocks, basic type checking, Snap→C transpilation.

**Pipeline:** Lexer → Parser → Type Checker → IR Gen → Optimizer → **C Emitter** → (GCC/Clang)

**Validation:** All Chunks 1-4 tests pass. Output is valid C that compiles with GCC/Clang.

---

### Stage 2 (S2): Type System Expansion — Chunks 5-7

**Goal:** Add type inference, compound types, and complete control flow semantics.

| Chunk | Deliverable | C Emitter Status |
| :--- | :--- | :--- |
| 5 | Hindley-Milner type inference | Monomorphized C functions |
| 6 | Compound types (list, dict) | C heap alloc/free with bounds checks |
| 7 | Ownership & borrowing | C retain/release for ARC; move tracking for `owned` |

**Key features active:** Parametric polymorphism, `list[T]`, `dict[K,V]`, move semantics, borrow checking (for `owned` types).

**Pipeline:** Lexer → Parser → HM Type Inference → IR Gen → Optimizer → **C Emitter** → (GCC/Clang)

**Validation:** All Chunks 1-7 tests pass. Polymorphic functions are monomorphized to C.

---

### Stage 3 (S3): Safety and Ergonomics — Chunks 8-10

**Goal:** Complete the safety story with Optional/Result, lifetime-based borrowing, and trait polymorphism.

| Chunk | Deliverable | C Emitter Status |
| :--- | :--- | :--- |
| 8 | Lifetimes and regions | C arena allocators with lifetime checks |
| 9 | Traits and structural typing | C vtables for dynamic dispatch; static dispatch via monomorphization |
| 10 | Optional/Result and error handling | C sum types (tagged unions) with exhaustiveness checks |

**Key features active:** Lifetime annotations, region-based arenas, trait bounds, `Optional[T]`, `Result[T,E]`, pattern matching, `?` operator.

**Pipeline:** Lexer → Parser → Full Type Checker (lifetimes, traits) → IR Gen → Optimizer → **C Emitter** → (GCC/Clang)

**Validation:** All Chunks 1-10 tests pass. Full Snap safety model is operational.

---

### Stage 4 (S4): Native Backend & Optimization — Chunks 11-12

**Goal:** Replace the C emitter with a direct LLVM backend for advanced optimization, plus compile-time evaluation.

| Chunk | Deliverable | Backend |
| :--- | :--- | :--- |
| 11 | Unsafe blocks and escape hatches | LLVM IR (raw pointer ops, no safety wrappers) |
| 12 | Compile-time evaluation (const) | LLVM IR (constant folding, static data embedding) |

**Key features active:** `unsafe` blocks, raw pointers, `const` evaluation, LLVM optimization passes (inlining, vectorization, loop optimizations).

**Pipeline:** Lexer → Parser → Full Type Checker → IR Gen → Optimizer → **LLVM Code Gen** → (LLVM opt + native linker)

**Validation:** All Chunks 1-12 tests pass. The compiler can optionally use the C backend (S1-S3 style) for platform portability or the LLVM backend for maximum performance.

---

### Stage Dependency Graph

```
S1 (Chunks 1-4)  ──>  S2 (Chunks 5-7)  ──>  S3 (Chunks 8-10)  ──>  S4 (Chunks 11-12)
     │                      │                       │                        │
     ▼                      ▼                       ▼                        ▼
 Snap→C transpiler     Type inference +        Full safety model         LLVM native
 ARC + dynamic +       compound types          Optional/Result           backend +
 extern blocks         + ownership             + traits + lifetimes      const eval
```

Each stage produces a working compiler. Stages are sequenced so that earlier stages provide immediate utility (C-transpilation), while later stages add safety, expressiveness, and optimization.
