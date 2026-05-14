# Implementation Plan: The Snap Standard Library (`std`)

> **Role:** Systems Engineer
> **Objective:** Develop a zero-overhead standard library providing high-performance primitives that map directly to machine instructions and system calls.

---

## 1. Architectural Philosophy: "The Thin Wrapper"
The Snap Standard Library is not a "runtime" in the traditional sense (like Python's VM); it is a collection of **intrinsics** and **thin wrappers**. 

**Core Constraints:**
*   **No Boxing:** All `std` types must have flat memory layouts.
*   **Zero-Cost Abstractions:** Calling a `std` function should result in the same assembly as a hand-written C call.
*   **ARC by Default:** Types use Automatic Reference Counting (ARC) for safe shared ownership. `Owned` variants are available for zero-overhead, no-refcounting mode.
*   **C ABI Compatibility:** Every primitive must be binary-compatible with C to allow seamless FFI (Foreign Function Interface) and C-transpilation output.

---

## 2. Core Module Specifications

### A. Memory & Data Primitives (`std.core`)
Focuses on the most basic building blocks of data.

#### 1. Arrays and Slices
*   **`Array[T]`**: A contiguous block of memory. Stack-allocated `Array[T, N]` is inline; heap-allocated `Array[T]` uses ARC by default (retain/release on clone, release on drop).
*   **`Slice[T]`**: A "fat pointer" consisting of `(pointer, length)`. Cloning a slice increments the backing ARC refcount.
*   **Zero Overhead Strategy**: 
    *   Slices are passed as two registers (ptr and len) in LLVM IR.
    *   Bounds checking is implemented via a branch that the LLVM optimizer can often eliminate through loop-invariant code motion.
    *   Provide `unsafe` blocks to bypass bounds checks for maximum performance.

#### 1b. Dynamic Type Helpers (`std.core.dynamic`)
*   **`type_id[T]()`**: Returns a unique `usize` identifier for type `T` at runtime.
*   **`type_name[T]()`**: Returns the compile-time name of `T` as a `&Slice[u8]`.
*   **`is_type[T, U](val: &T)`**: Checks if `T` and `U` are the same type at runtime.
*   Used for dynamic dispatch, debug assertions, and generic programming.

#### 2. Strings (`std.str`)
*   **Representation**: UTF-8 encoded byte arrays with ARC ownership by default.
*   **The "No-Copy" Slice**: String slicing creates a new `Slice[u8]` pointing to the original buffer, governed by Snap's lifetime tracking (borrowing).
*   **Zero Overhead Strategy**: 
    *   Map string concatenation to `memcpy` and `realloc`.
    *   Use Small String Optimization (SSO) for strings under 23 bytes to avoid heap allocation entirely.
    *   ARC heap strings share buffer via refcount; `OwnedString` skips refcounting for zero-overhead.

---

### B. Concurrency & Parallelism (`std.sync`)
Building a "Fearless Concurrency" model leveraging the Borrow Checker.

#### 1. Native Threads
*   **`Thread`**: A thin wrapper around `pthread_create` (POSIX) or `CreateThread` (Windows).
*   **Ownership Transfer**: Passing data to a thread requires **moving** ownership of that data into the thread's closure, preventing use-after-free across threads.

#### 2. Synchronization Primitives
*   **`Mutex[T]`**: A wrapper around OS mutexes. It *owns* the data it protects; to access the data, one must lock the mutex, which returns a `MutexGuard` (a temporary borrow).
*   **Atomics**: Map `std.atomic` types directly to LLVM atomic instructions (`atomic_rmw`, `cmpxchg`), ensuring hardware-level synchronization without locks.

---

### C. System Interface (`std.sys`)
Direct mapping to the OS kernel.

*   **Syscall Wrapper**: A set of inline functions that use the `syscall` instruction for common operations (file I/O, networking).
*   **Zero Overhead Strategy**: Use LLVM intrinsics to ensure these calls are not wrapped in unnecessary function prologues/epilogues.
*   **`extern from` blocks**: Users can import C libraries directly via `extern from` instead of waiting for native stdlib wrappers (see Section 7).

---

## 3. The "Zero Overhead" Implementation Bridge

To ensure no gap between syntax and machine code, the compiler must treat `std` specially:

1.  **Compiler Intrinsics**: Certain `std` functions (like `len()` or `copy()`) are not actual functions in a library file but **intrinsics**. The compiler replaces them directly with the optimal LLVM IR sequence during lowering.
2.  **Aggressive Inlining**: Every function in `std` is marked with an internal attribute equivalent to `__attribute__((always_inline))`.
3.  **Flat ABI**: No "object headers." A Snap `int` is exactly a 64-bit register; a Snap `struct` is exactly a C struct.

---

## 4. Implementation Roadmap (Phases)

### Phase 1: The Foundation (Bootstrapping)
*   Implement the `Slice` and `Array` types in the compiler's codegen, with ARC-aware cloning.
*   Build the basic memory allocator wrapper (`malloc`/`free`) integrated with Snap's Ownership model.
*   **Verification**: Compare generated assembly of a Snap array access vs. C array access (should be identical). C-transpilation output compiles with `gcc -Wall -Werror`.

### Phase 2: Text and I/O
*   Implement UTF-8 `String` primitives with ARC retain/release.
*   Create the `std.sys` wrappers for `stdout`/`stdin`.
*   **Verification**: Benchmark string slicing overhead against C's pointer arithmetic. Verify `snapc --emit-c` output compiles and runs correctly.

### Phase 3: Concurrency & Sync
*   Integrate `pthread` wrapper and implement the `Thread` primitive.
*   Build the `Mutex` and `Atomic` types, ensuring they integrate with the Borrow Checker to prevent data races at compile time.
*   **Verification**: Stress test with multi-threaded producers/consumers; verify zero crashes via ThreadSanitizer.

### Phase 4: The "Polish" (Optimization)
*   Implement Small String Optimization (SSO).
*   Add `unsafe` escape hatches for high-performance systems programming.
*   Add `Owned` variants (zero-overhead, no ARC).
*   Add `std.core.dynamic` runtime type helpers.
*   Add `extern from` block support for importing C libraries.
*   **Verification**: Final end-to-end performance suite vs C benchmarks. Verify `snapc --emit-c` output for all modules.

---

## 5. Concrete Type Definitions (LLVM/C ABI)

### 5.1 `Array[T, N]` — Fixed-size contiguous block

```c
// Stack-allocated Array[T, N]: no header, inline elements.
// LLVM IR: %Array = type { [N x T] }
// C equivalent: typedef struct { T data[N]; } Array_T_N;
//
// Heap-allocated Array[T]: behind a pointer with length prefix (ARC-default).
// LLVM IR: %HeapArray = type { i64, i64, [0 x T] }  // refcount, len, data
// C equivalent: typedef struct { i64 refcount; size_t len; T data[]; } HeapArray;
//
// OwnedArray[T] (zero-overhead, no ARC):
//   type OwnedArray[T] = struct:
//       ptr: *T
//       len: usize
//   LLVM IR: { T*, i64 }
//   No refcounting — direct ownership, same cost as raw C pointer+length.
//   Drop calls free() directly.
//
// ABI: When passed by value, [N x T] is inlined (unrolled for small N,
//      passed by pointer for large N per target ABI).
```

Memory layout for `Array[T, N]` (stack):
```
Offset  | Content
--------|--------
0       | T data[0]
sizeof(T)| T data[1]
...
N*sizeof(T)-sizeof(T) | T data[N-1]
```
Total size = `N * sizeof(T)`. No padding at end unless required by T alignment.

Memory layout for `Array[T]` (heap, dynamic, ARC-default):
```
Offset  | Size | Content
--------|------|--------
0       | 8    | i64 refcount (ARC, initialised to 1 on alloc)
8       | 8    | usize length
16      | ...  | T data[0..N-1]
```
On `clone()`: `refcount++`. On `drop()`: `refcount--`, free when zero.

### 5.2 `Slice[T]` — Fat pointer

```c
// LLVM IR: %Slice = type { T*, i64 }
// C equivalent: typedef struct { T* ptr; size_t len; } Slice_T;
// ABI: Passed in two registers (ptr in a GPR, len in a GPR).
//      For Apple ARM64: x0 = ptr, x1 = len.
//      For SysV x86_64: rdi = ptr, rsi = len.
//
// ARC note: Slice::clone() increments the backing buffer's refcount
// if the slice points into ARC-managed memory.
```

Memory layout for `Slice[T]`:
```
Offset  | Size | Content
--------|------|--------
0       | 8    | ptr: *T (pointer to first element)
8       | 8    | len: usize (number of elements)
```
Total size = 16 bytes. Aligned to 8 bytes.

### 5.3 `String` — UTF-8 with Small String Optimization

```c
// Total size: 32 bytes (three contiguous machine words)
// LLVM IR: %String = type { i64, i64, i64 }
// C equivalent:
//   typedef struct {
//       union {
//           char* heap_ptr;     // used when !is_inline
//           char inline_buf[8]; // first 8 bytes of SSO buffer
//       };
//       size_t len;             // length in bytes (not counting null)
//       size_t capacity;        // high bit = SSO flag, low bits = inline capacity or heap capacity
//   } String;
//
// SSO threshold: 22 bytes (fits in 8 + 8 + 6 = 22, remaining 2 bytes of third word hold capacity flags)
// Actually refined: inline data occupies ptr field (8 bytes) + len field (8 bytes) + 6 bytes of capacity field
// = 22 usable bytes. The top 2 bytes of the capacity field hold:
//   - bit 63: SSO flag (1 = inline, 0 = heap)
//   - bit 62: reserved
//   - bits 0-61: total heap allocation capacity when !is_inline
//
// ARC (heap strings): the heap allocation buffer has a refcount prefix:
//   typedef struct { i64 refcount; char data[]; } StringBuf;
// String.ptr points to data[0]; refcount is at ((i64*)ptr)[-1].
// Clone increments refcount; drop decrements and frees when zero.
// For SSO strings, refcount is implicitly 1 (no atomic RC needed).
//
// OwnedString (zero-overhead, no ARC):
//   type OwnedString = struct:
//       ptr: *u8
//       len: usize
//       capacity: usize
//   LLVM IR: { i8*, i64, i64 }
//   No refcounting. Calls free directly on drop. Same ABI as String but
//   clone performs a deep copy instead of incrementing refcount.
```

Memory layout for `String` (heap mode, len > 22):
```
Offset  | Size | Content
--------|------|--------
0       | 8    | heap_ptr: *u8 (points to heap allocation — refcount at ptr[-8])
8       | 8    | len: usize (current string length)
16      | 8    | capacity: usize (total heap allocation size, bit 63 = 0)
```
Total = 32 bytes.

Memory layout for `String` (inline mode, len <= 22):
```
Offset  | Size | Content
--------|------|--------
0       | 8    | inline_buf[0..7]: first 8 bytes of string data
8       | 8    | inline_buf[8..15]: next 8 bytes of string data  
16      | 6    | inline_buf[16..21]: last 6 bytes of string data
22      | 2    | padding + flags (bit 63 of original capacity field = 1 for SSO)
24      | ...  | (rest of word unused/padding)
```
Note: `len` field (offset 8) is repurposed for inline data. True length is computed as `capacity & 0x3F` when SSO flag is set. SSO refcount is implicitly 1.

```snap
type String = struct:
    ptr_or_inline: u64     // *u8 when heap, inline data when SSO
    len_or_data: u64       // length when heap, inline data when SSO
    cap_and_flags: u64     // capacity|SSO_flag when heap, inline_len|SSO_flag when SSO
```

### 5.4 `Mutex[T]` — Owning synchronization wrapper

```c
// LLVM IR: %Mutex = type { %pthread_mutex_t, T }
// C equivalent:
//   typedef struct {
//       pthread_mutex_t inner;  // 40 bytes on Linux x86_64 (pthread_mutex_t is opaque)
//       T data;                 // the protected value
//   } Mutex_T;
//
// sizeof(Mutex[T]) = sizeof(pthread_mutex_t) + sizeof(T) + padding
// On Linux x86_64: sizeof(pthread_mutex_t) = 40, alignment = 8
// On macOS ARM64:  sizeof(pthread_mutex_t) = 64, alignment = 8
//
// MutexGuard: a temporary borrow that holds a pointer to the locked mutex
//   C equivalent:
//     typedef struct {
//         T* data_ptr;    // pointer to unlocked data inside mutex
//         pthread_mutex_t* mutex_ptr;  // for unlock in drop
//     } MutexGuard_T;
```

```snap
type Mutex[T] = struct:
    inner: pthread_mutex_t  // opaque, size platform-dependent
    data: T                 // protected value, owned by the mutex

type MutexGuard[T] = struct:
    data_ptr: *T            // pointer to unlocked data
    mutex_ptr: *pthread_mutex_t  // pointer to mutex for unlocking
```

### 5.5 `Thread` — OS thread handle

```c
// LLVM IR: %Thread = type { i64 }  (pthread_t on POSIX, HANDLE on Windows)
// C equivalent (POSIX):
//   typedef struct { pthread_t inner; } Thread;
//   // sizeof(pthread_t) = 8 on Linux/macOS
//
// Thread function signature:
//   typedef void* (*thread_fn)(void*);
//   // The Snap compiler generates a thunk that moves the closure into a heap allocation
//   // and passes its pointer via the void* argument.
//
// Return value from Thread::join:
//   typedef struct { T value; bool panicked; } JoinResult_T;
```

```snap
type Thread = struct:
    inner: pthread_t       // 8 bytes (POSIX), 8 bytes (Windows HANDLE)

// Spawning signature:
fn Thread::spawn[T: Send](f: fn() -> T) -> Thread

// Join signature:
fn Thread::join(self: Thread) -> T    // blocks until thread completes, returns value
// If the thread panics, join re-panics in the calling thread.
```

---

## 6. Test File Templates

### 6.1 `tests/std/core_test.snap` — Array & Slice verification

```snap
// @test: Array basic allocation
fn test_array_new():
    let arr: Array[i32, 5] = Array::new([1, 2, 3, 4, 5])
    assert(arr.len() == 5)
    assert(arr[0] == 1)
    assert(arr[4] == 5)

// @test: Array bounds checking
fn test_array_bounds():
    let arr: Array[i32, 3] = Array::new([10, 20, 30])
    let result = try { arr[5] } catch IndexError { true }
    assert(result == true)

// @test: Slice from Array
fn test_slice_from_array():
    let arr: Array[i32, 4] = Array::new([1, 2, 3, 4])
    let s: Slice[i32] = Slice::from_array(&arr)
    assert(s.len() == 4)
    assert(s[0] == 1)

// @test: Slice sub-slicing
fn test_slice_sub():
    let arr: Array[i32, 4] = Array::new([10, 20, 30, 40])
    let sub = Slice::from_array(&arr).subslice(1, 3)
    assert(sub.len() == 2)
    assert(sub[0] == 20)
    assert(sub[1] == 30)

// Compiled binary verification steps:
//   1. snap build tests/std/core_test.snap -o /tmp/core_test
//   2. /tmp/core_test  # should exit 0
//   3. objdump -d /tmp/core_test | grep -A5 "array_get"
//      # Verify bounds check branch is present
//   4. snap build -O2 tests/std/core_test.snap -o /tmp/core_test_opt
//      # Verify optimizer eliminated bounds checks in simple loops
//
// C transpilation verification:
//   5. snapc --emit-c tests/std/core_test.snap -o /tmp/core_test.c
//   6. gcc -Wall -Werror -o /tmp/core_test_c /tmp/core_test.c
//   7. /tmp/core_test_c  # should exit 0
//   8. diff <(/tmp/core_test) <(/tmp/core_test_c)  # identical output
//
// Extern from example:
//   use extern "C" from "string.h":
//       fn strlen(s: *u8) -> usize
//   Users can import C libraries directly via extern from blocks,
//   bypassing the need to wait for native stdlib module coverage.
```

### 6.2 `tests/std/mem_test.snap` — Memory allocator

```snap
// @test: basic alloc and dealloc
fn test_alloc_free():
    let ptr = alloc(64)
    assert(ptr != null)
    dealloc(ptr, 64)

// @test: alloc_zeroed returns zeroed memory
fn test_alloc_zeroed():
    let ptr = alloc_zeroed(32)
    let slice = Slice::new(ptr as *u8, 32)
    for i in 0..32:
        assert(slice[i] == 0)
    dealloc(ptr, 32)

// @test: realloc preserves content
fn test_realloc():
    let ptr = alloc(16)
    Slice::new(ptr as *u8, 16)[0] = 42
    let new_ptr = realloc(ptr, 16, 32)
    assert(Slice::new(new_ptr as *u8, 16)[0] == 42)
    dealloc(new_ptr, 32)

// Compiled binary verification:
//   1. snap build tests/std/mem_test.snap -o /tmp/mem_test
//   2. valgrind --leak-check=full /tmp/mem_test  # verify no leaks
//   3. Compare assembly: objdump -d shows direct call to malloc/free
//
// C transpilation verification:
//   4. snapc --emit-c tests/std/mem_test.snap -o /tmp/mem_test.c
//   5. gcc -Wall -Werror -o /tmp/mem_test_c /tmp/mem_test.c
//   6. /tmp/mem_test_c  # should exit 0
//
// Extern from example:
//   use extern "C" from "stdlib.h":
//       fn malloc(size: usize) -> *u8
//       fn free(ptr: *u8)
//   The mem module is itself defined via extern; users can add their
//   own extern from blocks for platform-specific allocators.
```

### 6.3 `tests/std/str_basic_test.snap` — String (heap)

```snap
// @test: String new and empty
fn test_string_new():
    let s = String::new()
    assert(s.len() == 0)
    assert(s.capacity() >= 0)

// @test: String from literal
fn test_string_from():
    let s = String::from_str("hello")
    assert(s.len() == 5)
    assert(s.as_slice()[0] == 'h')

// @test: String push
fn test_string_push():
    let s = String::from_str("hello")
    s.push_char(' ')
    s.push_str(String::from_str("world").as_slice())
    assert(s.len() == 11)

// @test: String to slice
fn test_string_slice():
    let s = String::from_str("snap lang")
    let sub = s.as_slice().subslice(0, 4)
    assert(sub.len() == 4)

// @test: String clone (ARC retain)
fn test_string_clone():
    let s1 = String::from_str("hello")
    let s2 = s1.clone()  // ARC: refcount++, no copy
    assert(s1.len() == s2.len())
    assert(s1.as_ptr() == s2.as_ptr())  // same buffer

// Compiled binary verification:
//   1. snap build tests/std/str_basic_test.snap -o /tmp/str_test
//   2. /tmp/str_test
//   3. Verify no heap allocation for SSO strings:
//      LD_PRELOAD=/usr/lib/libmalloc_hook.so ./str_test  # should show 0 mallocs for short strings
//
// C transpilation verification:
//   4. snapc --emit-c tests/std/str_basic_test.snap -o /tmp/str_test.c
//   5. gcc -Wall -Werror -o /tmp/str_test_c /tmp/str_test.c
//   6. /tmp/str_test_c  # should exit 0
//   7. Verify String C struct layout matches:
//      grep "typedef struct" /tmp/str_test.c  # should show { i64 refcount; ... } if heap
//
// Extern from example:
//   use extern "C" from "stdio.h":
//       fn puts(s: *u8) -> i32
//   Instead of waiting for a std.sys print wrapper, users can import
//   puts directly via extern from.
```

### 6.4 `tests/std/str_sso_test.snap` — SSO verification

```snap
// @test: strings under 23 bytes use inline storage
fn test_sso_small():
    let s = String::from_str("tiny")   // 4 bytes < 23
    assert(s.is_inline() == true)
    assert(s.len() == 4)

// @test: strings over 22 bytes use heap
fn test_sso_large():
    let s = String::from_str("this is a very long string that exceeds sso limit")
    assert(s.is_inline() == false)

// @test: SSO string survives mutation
fn test_sso_push_overflow():
    let s = String::from_str("hello world")  // 11 bytes, inline
    s.push_str(String::from_str(" and goodbye").as_slice())  // now > 22
    assert(s.is_inline() == false)  // transitions to heap
    assert(s.len() == 25)

// @test: SSO performance
fn test_sso_bench():
    let iterations = 1000000
    let start = clock_monotonic()
    for i in 0..iterations:
        let s = String::from_str("short")
        _ = s.len()
    let elapsed = clock_monotonic() - start
    // SSO should be ~5x faster than heap-allocated equivalent
    print("SSO bench: {} ns/iter\n".format(elapsed / iterations))

// Compiled binary verification:
//   1. snap build -O2 tests/std/str_sso_test.snap -o /tmp/sso_test
//   2. /tmp/sso_test
//   3. objdump -d /tmp/sso_test: verify no malloc call in the SSO fast path
//   4. strace -e trace=brk /tmp/sso_test  # verify no brk for SSO strings
//
// C transpilation verification:
//   5. snapc --emit-c tests/std/str_sso_test.snap -o /tmp/sso_test.c
//   6. gcc -Wall -Werror -o /tmp/sso_test_c /tmp/sso_test.c
//   7. /tmp/sso_test_c  # should exit 0
//   8. Verify SSO flag bit handling: grep "SSO_FLAG" /tmp/sso_test.c
//
// Extern from example:
//   use extern "C" from "string.h":
//       fn memcpy(dst: *u8, src: *u8, n: usize) -> *u8
//   SSO transition uses memcpy internally; users could override with
//   their own extern from for platform-tuned memcpy.
```

### 6.5 `tests/std/syscall_test.snap` — System calls

```snap
// @test: getpid via syscall
fn test_sys_getpid():
    let pid = syscall(SYS_getpid, 0, 0, 0, 0, 0, 0)
    assert(pid > 0)

// @test: write to stdout
fn test_sys_write():
    let msg: Slice[u8] = Slice::from_array(&Array::new(['h', 'i', '\n']))
    let written = syscall(SYS_write, STDOUT_FILENO, msg.ptr as u64, msg.len(), 0, 0, 0)
    assert(written == 3)

// Compiled binary verification:
//   1. snap build tests/std/syscall_test.snap -o /tmp/sys_test
//   2. /tmp/sys_test  # should print "hi"
//   3. objdump -d /tmp/sys_test | grep "syscall"  # verify direct syscall instruction
//   4. Verify no PLT/GOT indirection: no calls to libc
//
// C transpilation verification:
//   5. snapc --emit-c tests/std/syscall_test.snap -o /tmp/sys_test.c
//   6. gcc -Wall -Werror -o /tmp/sys_test_c /tmp/sys_test.c
//   7. /tmp/sys_test_c  # should print "hi" via inline asm syscall
//   8. Verify C asm volatile matches Snap asm block
//
// Extern from example:
//   use extern "C" from "unistd.h":
//       fn getpid() -> i32
//   Users who prefer libc wrappers over raw syscalls can import them
//   via extern from; both approaches coexist.
```

### 6.6 `tests/std/io_test.snap` — File I/O

```snap
// @test: file open and read
fn test_file_read():
    let path = String::from_str("/tmp/snap_test.txt")
    let fd = File::open(path.as_slice(), O_RDONLY, 0)
    assert(fd.is_ok())
    let buf: Array[u8, 256]
    let n = File::read(fd.unwrap(), Slice::from_array(&buf))
    assert(n > 0)
    File::close(fd.unwrap())

// @test: file write
fn test_file_write():
    let path = String::from_str("/tmp/snap_test_out.txt")
    let fd = File::open(path.as_slice(), O_WRONLY | O_CREAT, 0o644)
    assert(fd.is_ok())
    let msg = String::from_str("hello snap\n")
    let n = File::write(fd.unwrap(), msg.as_slice())
    assert(n == 10)
    File::close(fd.unwrap())

// Compiled binary verification:
//   1. snap build tests/std/io_test.snap -o /tmp/io_test
//   2. /tmp/io_test
//   3. cat /tmp/snap_test_out.txt  # should contain "hello snap"
//   4. strace -e trace=openat,read,write /tmp/io_test  # verify correct syscalls
//
// C transpilation verification:
//   5. snapc --emit-c tests/std/io_test.snap -o /tmp/io_test.c
//   6. gcc -Wall -Werror -o /tmp/io_test_c /tmp/io_test.c
//   7. /tmp/io_test_c  # should create output file
//   8. diff <(/tmp/io_test) <(/tmp/io_test_c)  # identical behaviour
//
// Extern from example:
//   use extern "C" from "fcntl.h":
//       fn open(path: *u8, flags: i32, mode: i32) -> i32
//   Users can wrap their own OS-specific file APIs via extern from
//   without waiting for native std.sys.io expansion.
```

### 6.7 `tests/std/thread_test.snap` — Thread spawning

```snap
// @test: basic thread spawn and join
fn test_thread_basic():
    let t = Thread::spawn(fn ():
        print("hello from thread\n")
    )
    t.join()
    assert(true)

// @test: thread with return value
fn test_thread_return():
    let t = Thread::spawn(fn () -> i32:
        return 42
    )
    let result = t.join()
    assert(result == 42)

// @test: ownership moved into thread
fn test_thread_ownership():
    let data = String::from_str("thread-local data")
    let t = Thread::spawn(fn ():
        // data is moved into this closure, not borrowed
        print(data.as_slice())
        print("\n")
    )
    t.join()
    // error: data is no longer accessible here (moved)

// Compiled binary verification:
//   1. snap build tests/std/thread_test.snap -o /tmp/thread_test
//   2. /tmp/thread_test  # should print "hello from thread\n42\nthread-local data\n"
//   3. Verify pthread_create call in objdump:
//      objdump -d /tmp/thread_test | grep "call.*pthread_create"
//   4. ThreadSanitizer: clang -fsanitize=thread /tmp/thread_test  # zero races
//
// C transpilation verification:
//   5. snapc --emit-c tests/std/thread_test.snap -o /tmp/thread_test.c
//   6. gcc -Wall -Werror -lpthread -o /tmp/thread_test_c /tmp/thread_test.c
//   7. /tmp/thread_test_c  # should print same output
//   8. Verify pthread_create C call matches Snap thunk ABI
//
// Extern from example:
//   use extern "C" from "pthread.h":
//       fn pthread_create(thread: *pthread_t, attr: *pthread_attr_t,
//                         start_routine: *u8, arg: *u8) -> i32
//   The Thread module itself uses extern from internally; users can
//   extend with custom synchronisation primitives via their own extern from blocks.
```

### 6.8 `tests/std/mutex_test.snap` — Mutex

```snap
// @test: basic mutex lock/unlock
fn test_mutex_basic():
    let m = Mutex::new(0)
    {
        let guard = m.lock()
        *guard = 42
    }  // guard dropped here, mutex unlocked
    let guard = m.lock()
    assert(*guard == 42)

// @test: mutex across threads
fn test_mutex_threaded():
    let counter = Mutex::new(0)
    let num_threads = 10
    let iterations = 1000
    let mut threads: Array[Thread, 10]

    for i in 0..num_threads:
        threads[i] = Thread::spawn(fn ():
            for j in 0..iterations:
                let mut guard = counter.lock()
                *guard += 1
        )

    for i in 0..num_threads:
        threads[i].join()

    let final_count = *counter.lock()
    assert(final_count == num_threads * iterations)

// @test: MutexGuard lifetime prevents use-after-unlock
fn test_mutex_lifetime():
    let m = Mutex::new(42)
    let ref: &i32
    {
        let guard = m.lock()
        ref = guard.as_ref()
        // error: cannot return reference to locked data
        //       because guard is dropped here
    }

// Compiled binary verification:
//   1. snap build tests/std/mutex_test.snap -o /tmp/mutex_test
//   2. /tmp/mutex_test
//   3. ThreadSanitizer: verify zero data races
//   4. objdump: verify direct calls to pthread_mutex_lock/pthread_mutex_unlock
//
// C transpilation verification:
//   5. snapc --emit-c tests/std/mutex_test.snap -o /tmp/mutex_test.c
//   6. gcc -Wall -Werror -lpthread -o /tmp/mutex_test_c /tmp/mutex_test.c
//   7. /tmp/mutex_test_c  # should exit 0 with correct counter
//   8. Verify Mutex C struct matches Snap layout
//
// Extern from example:
//   use extern "C" from "pthread.h":
//       fn pthread_mutex_lock(mutex: *pthread_mutex_t) -> i32
//   Users can wrap alternative locking primitives (spinlocks, rwlocks)
//   via extern from, matching the same guard pattern.
```

### 6.9 `tests/std/atomic_test.snap` — Atomics

```snap
// @test: AtomicBool load/store
fn test_atomic_bool():
    let a = AtomicBool::new(true)
    assert(a.load(Relaxed) == true)
    a.store(false, Release)
    assert(a.load(Acquire) == false)

// @test: AtomicI64 compare-and-swap
fn test_atomic_cas():
    let a = AtomicI64::new(100)
    let swapped = a.compare_exchange(100, 200, AcqRel, Acquire)
    assert(swapped == true)
    assert(a.load(Relaxed) == 200)

// @test: AtomicI64 fetch_add
fn test_atomic_add():
    let a = AtomicI64::new(0)
    let prev = a.fetch_add(10, Relaxed)
    assert(prev == 0)
    assert(a.load(Relaxed) == 10)

// @test: lock-free flag from multiple threads
fn test_atomic_threaded():
    let flag = AtomicBool::new(false)
    let done = AtomicI64::new(0)
    let threads: Array[Thread, 4]
    for i in 0..4:
        threads[i] = Thread::spawn(fn ():
            while !flag.load(Acquire):
                spin_loop_hint()
            done.fetch_add(1, Release)
        )
    flag.store(true, Release)
    for i in 0..4:
        threads[i].join()
    assert(done.load(Relaxed) == 4)

// Compiled binary verification:
//   1. snap build tests/std/atomic_test.snap -o /tmp/atomic_test
//   2. /tmp/atomic_test
//   3. objdump -d /tmp/atomic_test | grep -E "lock cmpxchg|lock xadd|mfence"
//      # Verify hardware atomic instructions, NOT mutex calls
//   4. Verify no calls to pthread_mutex_lock in the critical path
//
// C transpilation verification:
//   5. snapc --emit-c tests/std/atomic_test.snap -o /tmp/atomic_test.c
//   6. gcc -Wall -Werror -lpthread -o /tmp/atomic_test_c /tmp/atomic_test.c
//   7. /tmp/atomic_test_c  # should exit 0
//   8. Verify C atomics use __sync or __atomic builtins (no pthread fallback)
//
// Extern from example:
//   use extern "C" from "stdatomic.h":
//       fn atomic_fetch_add(obj: *u64, val: u64, order: i32) -> u64
//   Users can mix Snap atomics with C11 atomics via extern from for
//   interoperability with existing C codebases.
```

### 6.10 `tests/std/fmt_test.snap` — Formatting & Printing

```snap
// @test: format integers
fn test_fmt_int():
    let s = fmt::format("value: {}", [42])
    assert(s == "value: 42")

// @test: format strings
fn test_fmt_str():
    let name = String::from_str("Snap")
    let s = fmt::format("hello {}\n", [name.as_slice()])
    assert(s == "hello Snap\n")

// @test: print and println
fn test_print():
    fmt::print(String::from_str("hello\n").as_slice())
    fmt::println(String::from_str("world").as_slice())

// @test: multiple format args
fn test_fmt_multi():
    let s = fmt::format("{} + {} = {}", [1, 2, 3])
    assert(s == "1 + 2 = 3")

// Compiled binary verification:
//   1. snap build tests/std/fmt_test.snap -o /tmp/fmt_test
//   2. /tmp/fmt_test  # should print "hello\nworld\n"
//   3. Verify output matches expected format strings
//   4. Benchmark: fmt::format should be within 2x of snprintf for same operation
//
// C transpilation verification:
//   5. snapc --emit-c tests/std/fmt_test.snap -o /tmp/fmt_test.c
//   6. gcc -Wall -Werror -o /tmp/fmt_test_c /tmp/fmt_test.c
//   7. /tmp/fmt_test_c  # should print "hello\nworld\n"
//   8. Verify no snprintf calls in C output: grep -c "snprintf" /tmp/fmt_test.c
//      # Expected: 0 — formatting is done with pure integer arithmetic
//
// Extern from example:
//   use extern "C" from "stdio.h":
//       fn printf(format: *u8, ...) -> i32
//   Users can fall back to C printf via extern from for complex format
//   strings that fmt::format does not yet support.
```

---

## 7. Chunked Build Plan

The following plan organizes the standard library build into 12 incremental, testable chunks. Each chunk's file paths, type/function signatures, ABI details, test procedures, and compiler dependencies are specified.

### Chunk 1: Core Data Primitives (Slice + Array Intrinsics)

**Goal:** Implement `Slice[T]` fat pointer and `Array[T, N]` fixed-size array with bounds-checked access. These are the foundation of every other module. ARC-aware `clone()` is included.

**Compiler Dependencies Required:**
- Generics (`[T]` type parameters, `[T, N]` const generic for Array)
- Fat pointer codegen: `Slice[T]` in LLVM must be `{ T*, i64 }` passed in two registers
- Intrinsic recognition: `len()`, `get()` must map to LLVM `extractvalue` + `icmp` + `br` for bounds check
- `unsafe` block parsing (for `get_unsafe`)
- `try`/`catch` handling for `IndexError` panics

**Source Files:**

`stdlib/core/slice.snap`:
```snap
pub type Slice[T] = struct:
    ptr: *T
    len: usize

pub fn Slice[T]::new(ptr: *T, len: usize) -> Slice[T]:
    return Slice { ptr, len }

pub fn Slice[T]::len(self: &Slice[T]) -> usize:
    return self.len  // compiler intrinsic: extractvalue

pub fn Slice[T]::get(self: &Slice[T], index: usize) -> &T:
    if index >= self.len:
        panic(IndexError)
    return &self.ptr[index]  // intrinsic: gep + load

pub unsafe fn Slice[T]::get_unsafe(self: &Slice[T], index: usize) -> &T:
    return &self.ptr[index]

pub fn Slice[T]::subslice(self: &Slice[T], start: usize, end: usize) -> Slice[T]:
    if start > end || end > self.len:
        panic(IndexError)
    return Slice { ptr: &self.ptr[start], len: end - start }

pub fn Slice[T]::as_ptr(self: &Slice[T]) -> *T:
    return self.ptr

// ARC-aware clone: if the backing allocation is refcounted,
// the compiler inserts a retain (refcount++) here.
// Slice itself is a shallow {ptr, len} copy.
pub fn Slice[T]::clone(self: &Slice[T]) -> Slice[T]:
    // compiler intrinsic: if backing store has refcount, increment it
    compiler_intrinsic("arc_retain_slice", self.ptr, self.len)
    return Slice { ptr: self.ptr, len: self.len }
```

`stdlib/core/array.snap`:
```snap
pub type Array[T, N: usize] = struct:
    data: [T, N]  // inline array, no indirection

pub fn Array[T, N]::new(data: [T, N]) -> Array[T, N]:
    return Array { data }

pub fn Array[T, N]::len(self: &Array[T, N]) -> usize:
    return N  // intrinsic: compile-time constant

pub fn Array[T, N]::get(self: &Array[T, N], index: usize) -> &T:
    if index >= N:
        panic(IndexError)
    return &self.data[index]

pub unsafe fn Array[T, N]::get_unsafe(self: &Array[T, N], index: usize) -> &T:
    return &self.data[index]
```

**ABI Details:**
- `Slice[T]` → LLVM `{ ptr, i64 }`, passed in 2 registers (x0,x1 on ARM64; rdi,rsi on x86_64 SysV)
- `Array[T, N]` → LLVM `[N x T]`, passed inline for small N, pointer-for large N
- Bounds check → LLVM `icmp uge i64 %index, %len` + `br i1` → panic block vs continue
- `get_unsafe` → LLVM `getelementptr` only, no branch
- `Slice::clone` → compiler inserts `atomicrmw add i64* %rcptr, 1` for ARC retain, or no-op for non-ARC backing

**Testing (Chunk 1):**

Snap source tests: `tests/std/core_test.snap` (see Section 6.1)

Binary verification:
```
snap build -g tests/std/core_test.snap -o /tmp/core_test
/tmp/core_test  # all assertions pass

# Verify fat pointer ABI:
objdump -d /tmp/core_test | grep -A10 "slice_len"
# Expected: mov x0, [x1+8] (or mov rax, [rsi+8] on x86) — direct field access

# Verify bounds check branch:
objdump -d /tmp/core_test | grep -E "cmp|b.cs|blo"
# Expected: cmp + conditional branch before gep

# Verify unsafe bypasses branch:
objdump -d /tmp/core_test | grep -A5 "get_unsafe"
# Expected: NO cmp/branch before gep

# ARC verification for clone:
objdump -d /tmp/core_test | grep -E "lock xadd|atomicrmw"
# Expected: atomic increment instruction in Slice::clone

# C transpilation verification:
snapc --emit-c tests/std/core_test.snap -o /tmp/core_test.c
gcc -Wall -Werror -o /tmp/core_test_c /tmp/core_test.c
/tmp/core_test_c  # should exit 0
```

---

### Chunk 2: Memory Allocator Wrapper (Heap Primitives)

**Goal:** Provide `malloc`/`free`/`realloc` wrappers that integrate with Snap's ownership model. This enables heap-allocated data structures (String, dynamic Array, etc.).

**Compiler Dependencies Required:**
- FFI to C functions (`extern` declarations for `malloc`, `free`, `realloc`, `calloc`)
- Ownership drop glue: compiler must call `dealloc` when owned pointer's scope ends
- `null` pointer literal support

**Source Files:**

`stdlib/core/mem.snap`:
```snap
extern fn malloc(size: usize) -> *u8
extern fn calloc(count: usize, size: usize) -> *u8
extern fn realloc(ptr: *u8, new_size: usize) -> *u8
extern fn free(ptr: *u8)

pub fn alloc(size: usize) -> *u8:
    let ptr = malloc(size)
    if ptr == null:
        panic(OutOfMemory)
    return ptr

pub fn alloc_zeroed(size: usize) -> *u8:
    let ptr = calloc(1, size)
    if ptr == null:
        panic(OutOfMemory)
    return ptr

pub fn dealloc(ptr: *u8, size: usize):
    // size is unused in free path, but tracked by compiler for future custom allocators
    free(ptr)

pub fn realloc_ptr(ptr: *u8, old_size: usize, new_size: usize) -> *u8:
    let new_ptr = realloc(ptr, new_size)
    if new_ptr == null:
        panic(OutOfMemory)
    return new_ptr

pub fn copy_nonoverlapping(src: *u8, dst: *u8, count: usize):
    // intrinsic: maps to LLVM @llvm.memcpy
    unsafe:
        asm("llvm.memcpy.p0i8.p0i8.i64", dst, src, count, 1)
```

**ABI Details:**
- `alloc(n)` → `call i8* @malloc(i64 n)` — identical to C
- Ownership: compiler generates `call void @free(i8* %ptr)` at end of owner's scope
- `null` is the zero-initialized pointer (LLVM `null`), checked via `icmp eq`

**Testing (Chunk 2):**

Snap source tests: `tests/std/mem_test.snap` (see Section 6.2)

Binary verification:
```
snap build tests/std/mem_test.snap -o /tmp/mem_test
/tmp/mem_test

# Verify direct calls to libc:
objdump -d /tmp/mem_test | grep "call.*malloc"
# Expected: `call <malloc@plt>` or `bl _malloc`

# Valgrind leak check:
valgrind --leak-check=full --error-exitcode=1 /tmp/mem_test
# Expected: "All heap blocks were freed -- no leaks are possible"

# C transpilation verification:
snapc --emit-c tests/std/mem_test.snap -o /tmp/mem_test.c
gcc -Wall -Werror -o /tmp/mem_test_c /tmp/mem_test.c
/tmp/mem_test_c
valgrind --leak-check=full --error-exitcode=1 /tmp/mem_test_c
```

---

### Chunk 3: String Type (Heap-Only, Basic Operations with ARC)

**Goal:** Implement `String` with heap allocation for all sizes and ARC retain/release semantics. SSO is deferred to Chunk 4. This chunk provides `new`, `from_str`, `from_slice`, `clone`, `len`, `capacity`, `push_char`, `push_str`, `as_slice`, and ARC-aware `drop`.

**Compiler Dependencies Required:**
- Chunks 1-2 (Slice, alloc/dealloc, copy_nonoverlapping)
- `&str` lifetime tracking (string literals create `&Slice[u8]`)
- `self: &mut String` mutable borrows
- Drop trait (compiler inserts String::drop at scope exit)
- ARC intrinsics: `arc_retain(ptr)` and `arc_release(ptr)` for refcount management

**Source Files:**

`stdlib/str/string.snap`:
```snap
use std.core.slice::Slice
use std.core.mem::{alloc, dealloc, realloc_ptr, copy_nonoverlapping}

pub type String = struct:
    ptr: *u8
    len: usize
    capacity: usize

// Internal: minimum allocation for heap strings
const MIN_CAP: usize = 24

// ARC: refcount prefix offset (refcount is at ptr[-8])
const REFCOUNT_OFFSET: isize = -8

impl String:
    pub fn new() -> String:
        return String { ptr: null, len: 0, capacity: 0 }

    pub fn from_str(s: &str) -> String:
        let bytes = s.as_slice()  // &Slice[u8] borrow from string literal
        return String::from_slice(bytes)

    pub fn from_slice(s: &Slice[u8]) -> String:
        if s.len() == 0:
            return String::new()
        // Allocate with room for refcount prefix
        let alloc_size = s.len() + 8  // 8 bytes for refcount
        let buf = alloc(alloc_size)
        // Store refcount = 1 at start
        unsafe:
            *(buf as *i64) = 1
        // Copy string data after refcount
        let data_ptr = buf + 8
        copy_nonoverlapping(s.as_ptr(), data_ptr, s.len())
        return String { ptr: data_ptr, len: s.len(), capacity: s.len() }

    // ARC: retain the buffer (increment refcount when cloning)
    pub fn clone(self: &String) -> String:
        if self.capacity > 0:
            // Compiler intrinsic: atomic increment of refcount at ptr[-8]
            compiler_intrinsic("arc_retain", self.ptr)
        return String { ptr: self.ptr, len: self.len, capacity: self.capacity }

    pub fn len(self: &String) -> usize:
        return self.len

    pub fn capacity(self: &String) -> usize:
        return self.capacity

    pub fn as_slice(self: &String) -> &Slice[u8]:
        return &Slice::new(self.ptr, self.len)

    pub fn as_ptr(self: &String) -> *u8:
        return self.ptr

    pub fn is_empty(self: &String) -> bool:
        return self.len == 0

    pub fn push_char(self: &mut String, c: u8):
        let new_len = self.len + 1
        if new_len > self.capacity:
            self.reserve(1)
        unsafe:
            self.ptr[self.len] = c
        self.len = new_len

    pub fn push_str(self: &mut String, s: &Slice[u8]):
        let new_len = self.len + s.len()
        if new_len > self.capacity:
            self.reserve(s.len())
        copy_nonoverlapping(s.as_ptr(), self.ptr + self.len, s.len())
        self.len = new_len

    pub fn reserve(self: &mut String, additional: usize):
        let needed = self.len + additional
        if needed <= self.capacity:
            return
        let new_cap = max(needed, max(self.capacity * 2, MIN_CAP))
        if self.capacity == 0:
            let alloc_size = new_cap + 8
            let buf = alloc(alloc_size)
            unsafe:
                *(buf as *i64) = 1
            self.ptr = buf + 8
        else:
            // Realloc preserves refcount; move data, keep refcount = 1
            let old_base = self.ptr + REFCOUNT_OFFSET
            let new_alloc_size = new_cap + 8
            let new_base = realloc_ptr(old_base, self.capacity + 8, new_alloc_size)
            self.ptr = new_base + 8
        self.capacity = new_cap

    pub fn clear(self: &mut String):
        self.len = 0

    // ARC drop glue: decrement refcount; free if zero
    pub fn drop(self: &mut String):
        if self.capacity > 0:
            // Compiler intrinsic: atomic decrement of refcount at ptr[-8]
            // Returns true if refcount reached zero (should free)
            let should_free = compiler_intrinsic("arc_release", self.ptr)
            if should_free:
                let base_ptr = self.ptr + REFCOUNT_OFFSET
                dealloc(base_ptr, self.capacity + 8)
```

**ABI Details:**
- `String` → LLVM `{ ptr, i64, i64 }` (24 bytes), aligned 8
- Heap allocation: `{ i64 refcount, [cap x i8] data }` — refcount at base, data at base+8
- `from_slice` allocates `cap + 8`, stores refcount=1 in first 8 bytes, copies data after
- `from_str` borrows the literal's `&Slice[u8]`, then ARC-allocates and memcpys into heap
- `clone` → `atomicrmw add i64* %rcptr, 1` (or non-atomic for single-threaded mode)
- `drop` → `atomicrmw sub i64* %rcptr, 1` + compare + conditional `free`
- `push_char` generates: `icmp ugt %new_len, %capacity` → branch to `reserve` or inline store at `%ptr[%len]`
- Push operations stay unchanged (they mutate unique-ownership strings)

**Testing (Chunk 3):**

Snap source tests: `tests/std/str_basic_test.snap` (see Section 6.3)

Binary verification:
```
snap build -g tests/std/str_basic_test.snap -o /tmp/str_test
/tmp/str_test

# Verify String layout:
snap build -g -emit-llvm tests/std/str_basic_test.snap -o /tmp/str_test.ll
grep "%String = type" /tmp/str_test.ll
# Expected: %String = type { i8*, i64, i64 }

# Verify ARC retain/release in clone and drop:
objdump -d /tmp/str_test | grep -E "lock xadd|add.*0x1"
# Expected: atomic increment in clone, atomic decrement in drop

# Verify no inline shenanigans (all strings heap-allocated):
otool -l /tmp/str_test | grep malloc  # macOS
# or: strace -e trace=brk /tmp/str_test
# Expected: brk/mmap calls for every string

# C transpilation verification:
snapc --emit-c tests/std/str_basic_test.snap -o /tmp/str_test.c
gcc -Wall -Werror -o /tmp/str_test_c /tmp/str_test.c
/tmp/str_test_c
# Verify refcount field in C output:
grep "refcount" /tmp/str_test.c
# Expected: refcount field present in String buffer struct
```

---

### Chunk 4: String SSO (Small String Optimization)

**Goal:** Extend `String` to use inline storage for strings ≤ 22 bytes, avoiding heap allocation in the common case. This is the "optimization" layer on top of Chunk 3.

**Compiler Dependencies Required:**
- Chunks 1-3 (String heap impl, alloc/dealloc)
- Bitwise operations on integer union fields
- Compiler recognition of `is_inline()` to allow dead code elimination of the heap path

**Source Files (extend `stdlib/str/string.snap`):**

```snap
// SSO constants
const INLINE_CAP: usize = 22
const SSO_FLAG_BIT: u64 = 1 << 63
const CAP_MASK: u64 = SSO_FLAG_BIT - 1  // all lower 63 bits

// Revised String layout:
// When is_inline():
//   ptr_or_inline: first 8 bytes of string data
//   len_or_data:   next 8 bytes of string data
//   cap_and_flags: next 6 bytes of string data (bytes 16-21)
//                  + bit 63 = 1 (SSO flag)
//                  + bits 0-5 = inline length
// When !is_inline():
//   ptr_or_inline: heap pointer
//   len_or_data:   length
//   cap_and_flags: bit 63 = 0, bits 0-61 = capacity

pub type String = struct:
    ptr_or_inline: u64
    len_or_data: u64
    cap_and_flags: u64

impl String:
    // Override (or add new) constructors:
    pub fn from_slice(s: &Slice[u8]) -> String:
        if s.len() <= INLINE_CAP:
            // Inline path: copy bytes into struct fields
            let mut result: String
            unsafe:
                // Copy first 8 bytes into ptr_or_inline
                if s.len() > 0:
                    copy_nonoverlapping(s.as_ptr(), &result.ptr_or_inline as *u8, min(s.len(), 8))
                // Copy next 8 bytes into len_or_data
                if s.len() > 8:
                    copy_nonoverlapping(s.as_ptr() + 8, &result.len_or_data as *u8, min(s.len() - 8, 8))
                // Copy remaining into lower bytes of cap_and_flags
                if s.len() > 16:
                    let inline_remain = s.len() - 16
                    copy_nonoverlapping(s.as_ptr() + 16, &result.cap_and_flags as *u8, inline_remain)
            // Set SSO flag + inline length in cap_and_flags
            result.cap_and_flags = SSO_FLAG_BIT | (s.len() as u64)
            return result
        else:
            // Heap path (Chunk 3 logic with ARC)
            let alloc_size = s.len() + 8  // 8 bytes for refcount
            let buf = alloc(alloc_size)
            unsafe:
                *(buf as *i64) = 1  // refcount = 1
            let data_ptr = buf + 8
            copy_nonoverlapping(s.as_ptr(), data_ptr, s.len())
            return String {
                ptr_or_inline: data_ptr as u64,
                len_or_data: s.len() as u64,
                cap_and_flags: s.len() as u64  // bit 63 = 0 (heap)
            }

    pub fn len(self: &String) -> usize:
        if self.is_inline():
            return (self.cap_and_flags & 0x3F) as usize  // low 6 bits
        else:
            return self.len_or_data as usize

    pub fn capacity(self: &String) -> usize:
        if self.is_inline():
            return INLINE_CAP
        else:
            return (self.cap_and_flags & CAP_MASK) as usize

    pub fn is_inline(self: &String) -> bool:
        return (self.cap_and_flags & SSO_FLAG_BIT) != 0

    pub fn as_slice(self: &String) -> &Slice[u8]:
        if self.is_inline():
            return &Slice::new(&self.ptr_or_inline as *u8, self.len())
        else:
            return &Slice::new(self.ptr_or_inline as *u8, self.len())

    pub fn as_ptr(self: &String) -> *u8:
        if self.is_inline():
            return &self.ptr_or_inline as *u8
        else:
            return self.ptr_or_inline as *u8

    pub fn push_char(self: &mut String, c: u8):
        let new_len = self.len() + 1
        if self.is_inline() && new_len <= INLINE_CAP:
            // Inline push: write byte at position len
            unsafe:
                let dst = &self.ptr_or_inline as *u8 + self.len()
                *dst = c
            self.cap_and_flags = SSO_FLAG_BIT | (new_len as u64)  // update inline length
        else:
            // Transition to heap if necessary, then heap push
            self.transition_to_heap()
            // Now perform heap push (reuse Chunk 3 logic)
            // ... (heap push_str logic, same as Chunk 3)

        pub fn clone(self: &String) -> String:
        if self.is_inline():
            // SSO clone: shallow copy of inline bytes (refcount implicitly 1)
            return String {
                ptr_or_inline: self.ptr_or_inline,
                len_or_data: self.len_or_data,
                cap_and_flags: self.cap_and_flags
            }
        else:
            // Heap clone: ARC retain
            compiler_intrinsic("arc_retain", self.ptr_or_inline as *u8)
            return String {
                ptr_or_inline: self.ptr_or_inline,
                len_or_data: self.len_or_data,
                cap_and_flags: self.cap_and_flags
            }

    // Internal: move inline data to heap
    fn transition_to_heap(self: &mut String):
        if !self.is_inline():
            return
        let inline_len = self.len()
        let alloc_size = max(inline_len * 2, MIN_CAP) + 8
        let buf = alloc(alloc_size)
        unsafe:
            *(buf as *i64) = 1  // refcount = 1
        let data_ptr = buf + 8
        copy_nonoverlapping(&self.ptr_or_inline as *u8, data_ptr, inline_len)
        self.ptr_or_inline = data_ptr as u64
        self.len_or_data = inline_len as u64
        self.cap_and_flags = max(inline_len * 2, MIN_CAP) as u64  // bit 63 = 0 (heap)

    pub fn drop(self: &mut String):
        if self.is_inline():
            // Inline strings have nothing to free; refcount implicitly 1
            return
        // Heap path: ARC release
        let should_free = compiler_intrinsic("arc_release", self.ptr_or_inline as *u8)
        if should_free:
            let capacity = (self.cap_and_flags & CAP_MASK) as usize
            let base_ptr = (self.ptr_or_inline as *u8) + REFCOUNT_OFFSET
            dealloc(base_ptr, capacity + 8)
```

**ABI Details:**
- `String` layout unchanged (still 24 bytes, 3 × u64)
- `is_inline()` → `icmp ne i64 (%cap_and_flags & 0x8000000000000000), 0` → single `bt` instruction on x86
- `len()` for inline → `and %cap_and_flags, 0x3F` → single `and` instruction
- Inline `as_slice()` → `lea` to get address of first field for ptr, `and` for len → no heap dereference
- The compiler MUST eliminate the dead heap branch when `is_inline()` is known at compile time (constant-folding on known-small string literals)
- SSO clone: direct field copy (no atomic op)
- Heap clone: `atomicrmw add` on refcount

**Testing (Chunk 4):**

Snap source tests: `tests/std/str_sso_test.snap` (see Section 6.4)

Binary verification:
```
snap build -O2 tests/std/str_sso_test.snap -o /tmp/sso_test
/tmp/sso_test

# Verify zero heap allocation for SSO path:
# macOS:
export DYLD_LIBRARY_PATH=
sudo dtrun -t malloc -n /tmp/sso_test 2>&1 | grep "malloc"
# Expected: NO malloc calls for small strings

# Linux:
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libmalloc_intercept.so /tmp/sso_test

# Verify inline layout:
snap build -g -emit-llvm tests/std/str_sso_test.snap -o /tmp/sso_test.ll
grep "%String = type" /tmp/sso_test.ll
# Still: %String = type { i64, i64, i64 }

# Verify SSO transition (inline→heap) generates copy:
objdump -d /tmp/sso_test | grep -E "call.*memcpy|rep movsb"
# Expected: memcpy from inline fields to heap when pushing past 22 bytes

# C transpilation verification:
snapc --emit-c tests/std/str_sso_test.snap -o /tmp/sso_test.c
gcc -Wall -Werror -o /tmp/sso_test_c /tmp/sso_test.c
/tmp/sso_test_c
```

---

### Chunk 5: Owned Variants (ARC-Free Zero-Overhead Types)

**Goal:** Provide `OwnedSlice[T]`, `OwnedString`, and `OwnedArray[T]` that skip all refcounting. These are for performance-critical paths where the ownership model is a single owner (no sharing). Clone performs a deep copy; drop frees directly.

**Compiler Dependencies Required:**
- Chunks 1-4 (Slice, Array, String, alloc/dealloc)
- Drop glue for owned variants (direct free, no ARC)
- Distinction between ARC and owned types in generics

**Source Files:**

`stdlib/core/owned.snap`:
```snap
use std.core.slice::Slice
use std.core.mem::{alloc, dealloc, copy_nonoverlapping}

// OwnedSlice: no refcounting, deep clone
pub type OwnedSlice[T] = struct:
    ptr: *T
    len: usize

pub fn OwnedSlice[T]::new(ptr: *T, len: usize) -> OwnedSlice[T]:
    return OwnedSlice { ptr, len }

pub fn OwnedSlice[T]::len(self: &OwnedSlice[T]) -> usize:
    return self.len

pub fn OwnedSlice[T]::get(self: &OwnedSlice[T], index: usize) -> &T:
    if index >= self.len:
        panic(IndexError)
    return &self.ptr[index]

pub fn OwnedSlice[T]::as_ptr(self: &OwnedSlice[T]) -> *T:
    return self.ptr

pub fn OwnedSlice[T]::clone(self: &OwnedSlice[T]) -> OwnedSlice[T]:
    // Deep copy (no ARC)
    let new_ptr = alloc(self.len * sizeof(T))
    copy_nonoverlapping(self.ptr as *u8, new_ptr as *u8, self.len * sizeof(T))
    return OwnedSlice { ptr: new_ptr, len: self.len }

pub fn OwnedSlice[T]::drop(self: &mut OwnedSlice[T]):
    if self.len > 0:
        dealloc(self.ptr as *u8, self.len * sizeof(T))

// OwnedString: no refcounting, deep clone, no SSO
pub type OwnedString = struct:
    ptr: *u8
    len: usize
    capacity: usize

impl OwnedString:
    pub fn new() -> OwnedString:
        return OwnedString { ptr: null, len: 0, capacity: 0 }

    pub fn from_slice(s: &Slice[u8]) -> OwnedString:
        if s.len() == 0:
            return OwnedString::new()
        let buf = alloc(s.len())
        copy_nonoverlapping(s.as_ptr(), buf, s.len())
        return OwnedString { ptr: buf, len: s.len(), capacity: s.len() }

    pub fn len(self: &OwnedString) -> usize:
        return self.len

    pub fn as_slice(self: &OwnedString) -> &Slice[u8]:
        return &Slice::new(self.ptr, self.len)

    pub fn clone(self: &OwnedString) -> OwnedString:
        // Deep copy (no ARC)
        if self.capacity == 0:
            return OwnedString::new()
        let buf = alloc(self.len)
        copy_nonoverlapping(self.ptr, buf, self.len)
        return OwnedString { ptr: buf, len: self.len, capacity: self.len }

    pub fn drop(self: &mut OwnedString):
        if self.capacity > 0:
            dealloc(self.ptr, self.capacity)
```

**ABI Details:**
- `OwnedSlice[T]` → LLVM `{ T*, i64 }` (identical to `Slice[T]` in layout, no ARC)
- `OwnedString` → LLVM `{ i8*, i64, i64 }` (identical to `String` in layout, no ARC)
- `clone` → calls `alloc` + `memcpy` (deep copy)
- `drop` → calls `free` directly (no atomic decrement)
- Zero overhead: same cost as raw C `malloc`/`free` pairs

**Testing (Chunk 5):**

Snap source tests: `tests/std/owned_test.snap` (new test file)

```snap
// @test: OwnedSlice basic
fn test_owned_slice():
    let arr: Array[i32, 3] = Array::new([1, 2, 3])
    let os = OwnedSlice::new(&arr.data[0] as *i32, 3)
    assert(os.len() == 3)
    assert(os.get(0) == 1)

// @test: OwnedString no ARC
fn test_owned_string():
    let s = OwnedString::from_slice(Slice::from_str("hello"))
    let s2 = s.clone()  // deep copy, not ARC
    assert(s.as_ptr() != s2.as_ptr())  // different buffers
    assert(s.len() == s2.len())

// @test: OwnedString drop frees
fn test_owned_drop():
    let s = OwnedString::from_slice(Slice::from_str("test"))
    // dropped at scope exit, valgrind should show zero leaks

// Compiled binary verification:
//   1. snap build -O2 tests/std/owned_test.snap -o /tmp/owned_test
//   2. /tmp/owned_test
//   3. Verify NO atomic instructions:
//      objdump -d /tmp/owned_test | grep -E "lock xadd|mfence"
//      # Expected: empty — no refcounting overhead
//   4. Verify direct free calls:
//      objdump -d /tmp/owned_test | grep "call.*free"
//      # Expected: direct free, no atomic decrement before it

// C transpilation verification:
//   5. snapc --emit-c tests/std/owned_test.snap -o /tmp/owned_test.c
//   6. gcc -Wall -Werror -o /tmp/owned_test_c /tmp/owned_test.c
//   7. /tmp/owned_test_c
//   8. Verify no refcount field in C output:
//      grep "refcount" /tmp/owned_test.c
//      # Expected: empty (owned types have no ARC fields)

// Extern from example:
//   use extern "C" from "stdlib.h":
//       fn malloc(size: usize) -> *u8
//       fn free(ptr: *u8)
//   Owned variants map 1:1 to raw C malloc/free, making extern from
//   wrappers trivial to write for custom allocators.
```

---

### Chunk 6: Extern Wrappers & Dynamic Type Module

**Goal:** Provide `std.core.dynamic` with runtime type checking utilities, and establish the pattern for generating `extern from` wrappers for C libraries. This chunk enables users to import C libraries immediately without waiting for native stdlib coverage.

**Compiler Dependencies Required:**
- Chunks 1-2 (Slice, basic types)
- `extern from` block parsing
- Runtime type information (RTTI): `type_id`, `type_name` intrinsics

**Source Files:**

`stdlib/core/dynamic.snap`:
```snap
// Runtime type identification utilities

// Returns a unique usize identifier for type T at compile time.
// The same type always produces the same ID within a compilation unit.
pub fn type_id[T]() -> usize:
    return compiler_intrinsic("type_id", T)

// Returns the compile-time name of type T as a string slice.
// Useful for debugging, reflection, and error messages.
pub fn type_name[T]() -> &Slice[u8]:
    return compiler_intrinsic("type_name", T)

// Checks if types T and U are the same type at runtime.
pub fn is_type[T, U](val: &T) -> bool:
    return type_id[T]() == type_id[U]()

// Dynamic downcast (unsafe): attempts to reinterpret a reference
// from one type to another. Returns null if types don't match.
pub unsafe fn downcast[T, U](val: &T) -> ?&U:
    if is_type[T, U](val):
        return &(val as *T as *U as *U)
    return null

// Type-erased container for dynamic dispatch
pub type Any = struct:
    type_id: usize
    data: *u8

impl Any:
    pub fn new[T](val: T) -> Any:
        let ptr = alloc(sizeof(T))
        unsafe:
            copy_nonoverlapping(&val as *u8, ptr, sizeof(T))
        return Any {
            type_id: type_id[T](),
            data: ptr
        }

    pub unsafe fn get[T](self: &Any) -> ?&T:
        if self.type_id == type_id[T]():
            return &(self.data as *T)
        return null

    pub fn drop(self: &mut Any):
        dealloc(self.data, sizeof(T))  // T is unknown here; size stored implicitly
```

`stdlib/sys/extern_wrapper_gen.snap` (documentation / generator):
```snap
// This file documents the pattern for generating extern from wrappers.
// Users can import any C library directly without waiting for native
// stdlib module support.
//
// Example: wrapping POSIX socket API
//
// use extern "C" from "sys/socket.h":
//     fn socket(domain: i32, type: i32, protocol: i32) -> i32
//     fn bind(sockfd: i32, addr: *u8, addrlen: u32) -> i32
//     fn listen(sockfd: i32, backlog: i32) -> i32
//     fn accept(sockfd: i32, addr: *u8, addrlen: *u32) -> i32
//     fn connect(sockfd: i32, addr: *u8, addrlen: u32) -> i32
//     fn send(sockfd: i32, buf: *u8, len: usize, flags: i32) -> isize
//     fn recv(sockfd: i32, buf: *u8, len: usize, flags: i32) -> isize
//     fn close(fd: i32) -> i32
//
// Example: wrapping OpenSSL
//
// use extern "C" from "openssl/ssl.h":
//     fn SSL_new(ctx: *u8) -> *u8
//     fn SSL_connect(ssl: *u8) -> i32
//     fn SSL_write(ssl: *u8, buf: *u8, len: i32) -> i32
//     fn SSL_read(ssl: *u8, buf: *u8, len: i32) -> i32
//     fn SSL_free(ssl: *u8)
//
// Generator tool usage:
//   snap-extern-gen /usr/include/sys/socket.h > std/sys/socket.snap
//   snap-extern-gen /usr/include/openssl/ssl.h > std/crypto/openssl.snap
```

**ABI Details:**
- `type_id()` → compile-time constant `usize`, embedded in LLVM module as constant global
- `type_name()` → pointer to null-terminated string in `.rodata`
- `Any` → LLVM `{ i64, i8* }` (16 bytes) — type ID + data pointer

**Testing (Chunk 6):**

Snap source tests: `tests/std/dynamic_test.snap` (new test file)

```snap
// @test: type_id uniqueness
fn test_type_id():
    let id_i32 = type_id[i32]()
    let id_u32 = type_id[u32]()
    assert(id_i32 != id_u32)
    assert(type_id[i32]() == type_id[i32]())  // consistent

// @test: type_name
fn test_type_name():
    let name = type_name[i32]()
    // Expected: "i32" or similar compile-time string
    assert(name.len() > 0)

// @test: is_type
fn test_is_type():
    let x: i32 = 42
    assert(is_type[i32, i32](&x) == true)
    assert(is_type[i32, u64](&x) == false)

// @test: extern from usage (compile-time test)
// This test verifies the compiler accepts extern from blocks:
//   use extern "C" from "string.h":
//       fn strlen(s: *u8) -> usize

// Compiled binary verification:
//   1. snap build tests/std/dynamic_test.snap -o /tmp/dynamic_test
//   2. /tmp/dynamic_test
//   3. Verify type_id constants are embedded in .rodata:
//      objdump -s -j .rodata /tmp/dynamic_test | grep "i32"
//      # Expected: type name "i32" in read-only data

// C transpilation verification:
//   4. snapc --emit-c tests/std/dynamic_test.snap -o /tmp/dynamic_test.c
//   5. gcc -Wall -Werror -o /tmp/dynamic_test_c /tmp/dynamic_test.c
//   6. /tmp/dynamic_test_c

// Extern from example:
//   use extern "C" from "dlfcn.h":
//       fn dlopen(filename: *u8, flags: i32) -> *u8
//       fn dlsym(handle: *u8, symbol: *u8) -> *u8
//   Combine extern from + std.core.dynamic for full dynamic dispatch.
```

---

### Chunk 7: System Call Layer (Kernel Interface)

**Goal:** Provide raw syscall wrappers that map directly to the `syscall` instruction (Linux) or `svc` (ARM64). Zero indirection — no libc calls.

**Compiler Dependencies Required:**
- Inline assembly support (`asm()` blocks with register constraints)
- Raw integer register operations
- Conditional compilation (`#[cfg(target_os = "linux")]` etc.)

**Source Files:**

`stdlib/sys/syscall.snap`:
```snap
// Syscall number constants (Linux x86_64)
pub const SYS_read: usize = 0
pub const SYS_write: usize = 1
pub const SYS_open: usize = 2
pub const SYS_close: usize = 3
pub const SYS_mmap: usize = 9
pub const SYS_exit: usize = 60
pub const SYS_getpid: usize = 39
pub const SYS_nanosleep: usize = 35

// Standard file descriptors
pub const STDIN_FILENO: i32 = 0
pub const STDOUT_FILENO: i32 = 1
pub const STDERR_FILENO: i32 = 2

// Open flags
pub const O_RDONLY: i32 = 0
pub const O_WRONLY: i32 = 1
pub const O_RDWR: i32 = 2
pub const O_CREAT: i32 = 0x40
pub const O_TRUNC: i32 = 0x200
pub const O_APPEND: i32 = 0x400

// Linux x86_64 syscall ABI:
//   rax = syscall number
//   rdi = arg1
//   rsi = arg2
//   rdx = arg3
//   r10 = arg4
//   r8  = arg5
//   r9  = arg6
// Return: rax = result (negative = errno)
//
// Linux ARM64 syscall ABI:
//   x8 = syscall number
//   x0-x5 = args
// Return: x0 = result

pub fn syscall(number: usize, arg1: usize, arg2: usize, arg3: usize,
               arg4: usize, arg5: usize, arg6: usize) -> isize:
    #[cfg(target_arch = "x86_64")]
    let result: isize
    unsafe asm("syscall"
        : "={rax}" result
        : "{rax}" number, "{rdi}" arg1, "{rsi}" arg2,
          "{rdx}" arg3, "{r10}" arg4, "{r8}" arg5, "{r9}" arg6
        : "rcx", "r11"  // clobbered
        : "volatile")
    return result

    #[cfg(target_arch = "aarch64")]
    let result: isize
    unsafe asm("svc #0"
        : "={x0}" result
        : "{x8}" number, "{x0}" arg1, "{x1}" arg2,
          "{x2}" arg3, "{x3}" arg4, "{x4}" arg5, "{x5}" arg6
        : "x0", "x1", "x2", "x3", "x4", "x5", "x8"
        : "volatile")
    return result

// Helper: check syscall result for error
pub fn syscall_try(number: usize, arg1: usize, arg2: usize, arg3: usize,
                   arg4: usize, arg5: usize, arg6: usize) -> Result[usize, SyscallError]:
    let ret = syscall(number, arg1, arg2, arg3, arg4, arg5, arg6)
    if ret < 0:
        return Err(SyscallError { errno: (-ret) as usize })
    return Ok(ret as usize)

pub type SyscallError = struct:
    errno: usize

pub fn SyscallError::message(self: &SyscallError) -> &Slice[u8]:
    // Return static string for errno
    match self.errno:
        2 -> return &Slice::from_str("ENOENT: No such file or directory")
        _ -> return &Slice::from_str("Unknown error")
```

**ABI Details:**
- `syscall()` → LLVM inline asm with register constraints → single `syscall` instruction
- No stack frame for wrapper: `always_inline` ensures the asm block is emitted directly at the call site
- On x86_64, `syscall` clobbers `rcx` (saves RIP) and `r11` (saves RFLAGS); these must be in the clobber list
- Result checking: `icmp slt %ret, 0` → branch to error or ok path

**Testing (Chunk 7):**

Snap source tests: `tests/std/syscall_test.snap` (see Section 6.5)

Binary verification:
```
snap build -O2 tests/std/syscall_test.snap -o /tmp/sys_test
/tmp/sys_test  # should print "hi" directly without libc

# Verify NO libc calls at all:
objdump -d /tmp/sys_test | grep "call.*plt"
# Expected: empty (no PLT calls)

# Verify syscall instruction present:
objdump -d /tmp/sys_test | grep "syscall"
# Expected: at least one syscall instruction

# Verify no function prologue around syscall wrapper:
objdump -d /tmp/sys_test | grep -B5 "syscall"
# Expected: push rbp / mov rbp,rsp should NOT appear before syscall
# (the asm is inlined with no frame)

# strace verification:
strace -e trace=write,getpid /tmp/sys_test
# Expected:
#   getpid() = <pid>
#   write(1, "hi\n", 3) = 3

# C transpilation verification:
snapc --emit-c tests/std/syscall_test.snap -o /tmp/sys_test.c
gcc -Wall -Werror -o /tmp/sys_test_c /tmp/sys_test.c
/tmp/sys_test_c  # should print "hi"
objdump -d /tmp/sys_test_c | grep "syscall"
# Expected: syscall instruction present in C output too
```

---

### Chunk 8: File I/O (Open, Read, Write, Close)

**Goal:** Provide high-level `File` type wrapping syscall-based file operations. Supports `open`, `read`, `write`, `close`, `seek` via the raw syscall layer from Chunk 7.

**Compiler Dependencies Required:**
- Chunks 1-7 (syscall, Slice, String, alloc/dealloc)
- `Result[T, E]` type (Snap's built-in error handling)
- Lifetime tracking for `File` handles (close-on-drop)

**Source Files:**

`stdlib/sys/io.snap`:
```snap
use std.core.slice::Slice
use std.core.mem::dealloc
use std.str.string::String
use std.sys.syscall::*

pub type File = struct:
    fd: i32

// Error type for I/O operations
pub type IOError = struct:
    errno: usize
    message: String

impl File:
    pub fn open(path: &Slice[u8], flags: i32, mode: i32) -> Result[File, IOError]:
        #[cfg(target_os = "linux")]
        let ret = syscall_try(SYS_open, path.as_ptr() as usize, flags as usize, mode as usize, 0, 0, 0)
        match ret:
            Ok(fd) -> return Ok(File { fd: fd as i32 })
            Err(e) -> return Err(IOError { errno: e.errno, message: String::from_str("open failed") })

    pub fn close(self: &mut File):
        syscall_try(SYS_close, self.fd as usize, 0, 0, 0, 0, 0)
        // Ignore error in close (most implementations do)

    pub fn read(self: &File, buf: &mut Slice[u8]) -> Result[usize, IOError]:
        let ret = syscall_try(SYS_read, self.fd as usize, buf.as_ptr() as usize, buf.len(), 0, 0, 0)
        match ret:
            Ok(n) -> return Ok(n)
            Err(e) -> return Err(IOError { errno: e.errno, message: String::from_str("read failed") })

    pub fn write(self: &File, buf: &Slice[u8]) -> Result[usize, IOError]:
        let ret = syscall_try(SYS_write, self.fd as usize, buf.as_ptr() as usize, buf.len(), 0, 0, 0)
        match ret:
            Ok(n) -> return Ok(n)
            Err(e) -> return Err(IOError { errno: e.errno, message: String::from_str("write failed") })

    pub fn fd(self: &File) -> i32:
        return self.fd

    // Drop glue: close file descriptor
    pub fn drop(self: &mut File):
        self.close()
```

`stdlib/sys/stdio.snap`:
```snap
use std.core.slice::Slice
use std.sys.syscall::{SYS_write, STDOUT_FILENO, STDERR_FILENO, syscall}

pub fn print(s: &Slice[u8]):
    syscall(SYS_write, STDOUT_FILENO as usize, s.as_ptr() as usize, s.len(), 0, 0, 0)
    discard

pub fn println(s: &Slice[u8]):
    print(s)
    let newline: Slice[u8] = Slice::from_array(&Array::new(['\n']))
    syscall(SYS_write, STDOUT_FILENO as usize, newline.as_ptr() as usize, 1, 0, 0, 0)
    discard

pub fn eprint(s: &Slice[u8]):
    syscall(SYS_write, STDERR_FILENO as usize, s.as_ptr() as usize, s.len(), 0, 0, 0)
    discard
```

**ABI Details:**
- `File` → LLVM `{ i32 }` (4 bytes), but padded to 8 bytes in structs for alignment
- `open` returns `Result[File, IOError]` — LLVM `{ i32, i8, [3 x i8] }` with discriminant (`Ok = 0`, `Err = 1`)
- Drop glue for `File`: compiler inserts `SYS_close` call at scope exit, eliminating need for `defer` or manual close
- `print` / `println` → directly inlined syscall, no buffering, no libc stdio

**Testing (Chunk 8):**

Snap source tests: `tests/std/io_test.snap` (see Section 6.6)

Binary verification:
```
snap build -O2 tests/std/io_test.snap -o /tmp/io_test
/tmp/io_test

# Verify file was written:
cat /tmp/snap_test_out.txt
# Expected: "hello snap\n"

# strace verification:
strace -e trace=openat,read,write,close /tmp/io_test 2>&1
# Expected:
#   openat(AT_FDCWD, "/tmp/snap_test.txt", O_RDONLY) = 3
#   read(3, ...) = N
#   close(3) = 0
#   openat(AT_FDCWD, "/tmp/snap_test_out.txt", O_WRONLY|O_CREAT, 0644) = 3
#   write(3, "hello snap\n", 10) = 10
#   close(3) = 0

# Verify no libc FILE* usage (only fd-based):
objdump -d /tmp/io_test | grep "call.*fopen\|call.*fread\|call.*fwrite"
# Expected: empty — we use syscalls directly

# C transpilation verification:
snapc --emit-c tests/std/io_test.snap -o /tmp/io_test.c
gcc -Wall -Werror -o /tmp/io_test_c /tmp/io_test.c
/tmp/io_test_c
diff <(/tmp/io_test 2>&1) <(/tmp/io_test_c 2>&1)
# Expected: identical output
```

---

### Chunk 9: Thread Spawning

**Goal:** Wrap `pthread_create` / `pthread_join` into a safe `Thread` type that enforces ownership transfer (Send trait) at compile time. Closure is heap-allocated and its pointer passed as `void*` arg.

**Compiler Dependencies Required:**
- Chunks 1-2 (Slice, alloc/dealloc for closure boxing)
- FFI to `pthread_create`, `pthread_join`, `pthread_detach`
- Closure codegen: generating a thunk function `void* thread_thunk(void* env)` that calls the user closure
- Move semantics: closure must be moved (not borrowed) into the thread
- `Send` / `Sync` auto-trait inference on closure captures (borrow checker prevents sending non-Send types)

**Source Files:**

`stdlib/sync/thread.snap`:
```snap
use std.core.mem::{alloc, dealloc}

// POSIX pthread types
extern type pthread_t = usize  // opaque handle
extern type pthread_attr_t = usize

extern fn pthread_create(thread: *pthread_t, attr: *pthread_attr_t,
                         start_routine: *u8, arg: *u8) -> i32
extern fn pthread_join(thread: pthread_t, retval: **u8) -> i32
extern fn pthread_detach(thread: pthread_t) -> i32

pub type Thread = struct:
    inner: pthread_t
    joined: bool

// Internal: heap-allocated closure wrapper
// The compiler generates a thunk with signature:
//   extern "C" fn thunk(ptr: *u8) -> *u8
// that calls the user's closure and returns a boxed result.

impl Thread:
    pub fn spawn[T: Send](f: fn() -> T) -> Thread:
        // Compiler:
        //   1. Allocates closure + its captures on heap (env block)
        //   2. Generates a thunk function with C ABI that:
        //      - Casts void* arg to env block pointer
        //      - Calls the closure
        //      - Boxes the return value on heap (if T != ())
        //      - Returns pointer to boxed result
        //   3. Calls pthread_create with thunk and env block pointer
        let mut handle: pthread_t
        let env = alloc(closure_size)  // compiler determines size
        // ... compiler-generated move of closure + captures into env ...
        let ret = pthread_create(&handle, null, thunk_addr, env)
        if ret != 0:
            dealloc(env, closure_size)
            panic(ThreadSpawnError)
        return Thread { inner: handle, joined: false }

    pub fn join[T](self: &mut Thread) -> T:
        if self.joined:
            panic(DoubleJoinError)
        let mut result_ptr: *u8
        let ret = pthread_join(self.inner, &result_ptr)
        if ret != 0:
            panic(ThreadJoinError)
        self.joined = true
        // Move return value out of boxed result
        let result = move(*result_ptr as T)
        dealloc(result_ptr, sizeof(T))
        return result

    pub fn detach(self: &mut Thread):
        if self.joined:
            return
        pthread_detach(self.inner)
        self.joined = true

    // Drop glue: detach if not joined
    pub fn drop(self: &mut Thread):
        if !self.joined:
            self.detach()
```

**ABI Details:**
- `Thread` → LLVM `{ i64, i8 }` (pthread_t handle + bool joined), padded to 16 bytes
- Thread thunk ABI: `void* (*)(void*)` — matches `pthread_create`'s `start_routine` exactly
- Closure env block: compiler-allocated heap struct containing captures + function pointer
  ```
  struct {            // offset 0: function pointer to original closure
      fn_ptr: *u8,    // offset 8: capture 1
      capture1: T1,   // offset 8+sizeof(T1): capture 2
      capture2: T2,   // ...
  }
  ```
- Return value: boxed on heap for non-unit types (pointer returned via `pthread_join`'s `retval` param)

**Testing (Chunk 9):**

Snap source tests: `tests/std/thread_test.snap` (see Section 6.7)

Binary verification:
```
snap build -g tests/std/thread_test.snap -o /tmp/thread_test
/tmp/thread_test
# Expected output:
#   hello from thread
#   42
#   thread-local data

# Verify pthread_create/join calls:
objdump -d /tmp/thread_test | grep -E "call.*pthread_create|call.*pthread_join"
# Expected: direct PLT calls

# Verify thunk function exists:
objdump -d /tmp/thread_test | grep -A20 "<thread_thunk"
# Expected: a function that casts void* arg, calls the inner closure

# ThreadSanitizer:
clang -fsanitize=thread /tmp/thread_test -o /tmp/thread_test_tsan 2>/dev/null || true
/tmp/thread_test_tsan 2>&1 | grep "WARNING: ThreadSanitizer"
# Expected: empty (zero races)

# Verify ownership enforcement at compile time (negative test):
# If tests include a case that Sends a non-Send type, the compiler should reject it:
#   snap build tests/std/thread_bad_test.snap
#   Expected: "error: cannot send `Rc` across threads (trait `Send` is not implemented)"

# C transpilation verification:
snapc --emit-c tests/std/thread_test.snap -o /tmp/thread_test.c
gcc -Wall -Werror -lpthread -o /tmp/thread_test_c /tmp/thread_test.c
/tmp/thread_test_c  # should print same output
```

---

### Chunk 10: Mutex + MutexGuard

**Goal:** Provide a `Mutex[T]` that owns protected data and returns a `MutexGuard[T]` on lock. The guard implements `Deref` to provide access to the inner data. Drop releases the lock.

**Compiler Dependencies Required:**
- Chunks 1-2, 9 (generics, alloc/dealloc, Thread for testing)
- FFI to `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `pthread_mutex_destroy`
- `Deref` trait: `MutexGuard` implements `Deref` to `T`, allowing transparent access
- Drop trait on `MutexGuard`: unlocks on scope exit
- Borrow checker: `MutexGuard` holds a mutable borrow of `Mutex`, preventing multiple concurrent guards
- `Sync` auto-trait: `Mutex[T]` is `Sync` if `T` is `Send`

**Source Files:**

`stdlib/sync/mutex.snap`:
```snap
use std.core.mem::dealloc

// POSIX mutex types
extern type pthread_mutex_t = usize  // opaque, size varies by platform
extern type pthread_mutexattr_t = usize

const PTHREAD_MUTEX_INITIALIZER: usize = 0  // actual value is platform-specific

extern fn pthread_mutex_init(mutex: *pthread_mutex_t, attr: *pthread_mutexattr_t) -> i32
extern fn pthread_mutex_lock(mutex: *pthread_mutex_t) -> i32
extern fn pthread_mutex_unlock(mutex: *pthread_mutex_t) -> i32
extern fn pthread_mutex_destroy(mutex: *pthread_mutex_t) -> i32

pub type Mutex[T] = struct:
    inner: pthread_mutex_t
    data: T

pub type MutexGuard[T] = struct:
    data_ptr: *T
    mutex_ptr: *pthread_mutex_t

impl Mutex[T]:
    pub fn new(value: T) -> Mutex[T]:
        let mut m = Mutex {
            inner: 0,     // zero-initialized, then init
            data: value
        }
        let ret = pthread_mutex_init(&m.inner, null)
        if ret != 0:
            panic(MutexInitError)
        return m

    pub fn lock(self: &Mutex[T]) -> MutexGuard[T]:
        let ret = pthread_mutex_lock(&self.inner)
        if ret != 0:
            panic(MutexLockError)
        return MutexGuard {
            data_ptr: &self.data as *T,
            mutex_ptr: &self.inner as *pthread_mutex_t
        }

    // Drop glue: destroy mutex
    pub fn drop(self: &mut Mutex[T]):
        pthread_mutex_destroy(&self.inner)

impl MutexGuard[T]:
    pub fn as_ref(self: &MutexGuard[T]) -> &T:
        return unsafe { &*self.data_ptr }

    pub fn as_mut(self: &mut MutexGuard[T]) -> &mut T:
        return unsafe { &mut *self.data_ptr }

    // Derive Deref to T (compiler synthesizes):
    //   fn deref(self: &MutexGuard[T]) -> &T
    //   fn deref_mut(self: &mut MutexGuard[T]) -> &mut T

    // Drop glue: unlock mutex
    pub fn drop(self: &mut MutexGuard[T]):
        pthread_mutex_unlock(self.mutex_ptr)
```

**ABI Details:**
- `Mutex[T]` → LLVM `{ [opaque mutex size], T }` — e.g., on Linux x86_64: `{ [40 x i8], T }`
- `MutexGuard[T]` → LLVM `{ T*, i8* }` (pointer to data + pointer to mutex), 16 bytes
- `lock()` → returns `MutexGuard` on the stack (NRVO / sret if large); data pointer is derived from `getelementptr` on the mutex struct
- Drop glue order: `MutexGuard` dropped before `Mutex` (stack unwinding order)
  - `MutexGuard::drop` → `pthread_mutex_unlock`
  - `Mutex::drop` → `pthread_mutex_destroy`
- `Deref` on `MutexGuard[T]`: compiler generates `%guard.data_ptr` load → `%val = load T, T* %guard.data_ptr`

**Testing (Chunk 10):**

Snap source tests: `tests/std/mutex_test.snap` (see Section 6.8)

Binary verification:
```
snap build -g tests/std/mutex_test.snap -o /tmp/mutex_test
/tmp/mutex_test

# Verify pthread_mutex_lock/unlock calls:
objdump -d /tmp/mutex_test | grep -E "call.*pthread_mutex_lock|call.*pthread_mutex_unlock"
# Expected: exactly matched pairs

# Verify MutexGuard drop calls unlock:
objdump -d /tmp/mutex_test | grep -B10 "call.*pthread_mutex_unlock"
# Expected: unlock is called in the drop function of MutexGuard

# ThreadSanitizer race check:
/tmp/mutex_test
# Expected: correct counter = 10000 (10 threads × 1000 iterations each)

# Verify compiler prevents accessing data without lock (negative test):
// snap compile <<EOF
//   let m = Mutex::new(42)
//   print(m.data)  // error: field `data` is private
// EOF
// Expected: compiler error: "field `data` of `Mutex` is private"

# C transpilation verification:
snapc --emit-c tests/std/mutex_test.snap -o /tmp/mutex_test.c
gcc -Wall -Werror -lpthread -o /tmp/mutex_test_c /tmp/mutex_test.c
/tmp/mutex_test_c  # should exit 0 with correct counter
```

---

### Chunk 11: Atomics (Lock-Free Primitives)

**Goal:** Provide `AtomicBool`, `AtomicI64`, `AtomicU64` (and other integer widths) that map directly to LLVM atomic instructions: `atomicrmw` for fetch-add/sub/and/or/xor, `cmpxchg` for CAS, and `load atomic`/`store atomic` for basic ops. All without any mutex or OS lock.

**Compiler Dependencies Required:**
- Chunks 1-2 (types, memory ordering enums)
- LLVM atomic instruction lowering:
  - `load atomic T, T* %ptr acquire` → `mov` with acquire semantics
  - `store atomic T %val, T* %ptr release` → `mov` with release semantics
  - `atomicrmw add T* %ptr, T %val acqrel` → `lock xadd` on x86
  - `cmpxchg T* %ptr, T %expected, T %desired acqrel acquire` → `lock cmpxchg` on x86
- Compiler-recognized `Relaxed`, `Acquire`, `Release`, `AcqRel`, `SeqCst` memory ordering enum

**Source Files:**

`stdlib/sync/atomic.snap`:
```snap
pub type MemoryOrder = enum:
    Relaxed  // monotonic, no ordering guarantees
    Acquire  // load-acquire: prevents reordering of later loads/stores
    Release  // store-release: prevents reordering of earlier loads/stores
    AcqRel   // acquire + release (for RMW operations)
    SeqCst   // sequentially consistent (default if unspecified)

pub type AtomicBool = struct:
    value: bool  // stored as i8 in LLVM

pub type AtomicI64 = struct:
    value: i64

pub type AtomicU64 = struct:
    value: u64

pub type AtomicI32 = struct:
    value: i32

pub type AtomicU32 = struct:
    value: u32

impl AtomicBool:
    pub fn new(initial: bool) -> AtomicBool:
        return AtomicBool { value: initial }

    // intrinsic: maps to LLVM `load atomic i8, i8* %ptr acquire`
    pub fn load(self: &AtomicBool, order: MemoryOrder) -> bool:
        return compiler_intrinsic("atomic_load", &self.value, order)

    // intrinsic: maps to LLVM `store atomic i8 %val, i8* %ptr release`
    pub fn store(self: &mut AtomicBool, val: bool, order: MemoryOrder):
        compiler_intrinsic("atomic_store", &mut self.value, val as i8, order)

    // intrinsic: maps to LLVM `cmpxchg i8* %ptr, i8 %expected, i8 %desired`
    pub fn compare_exchange(self: &mut AtomicBool, expected: bool, desired: bool,
                            success_order: MemoryOrder, failure_order: MemoryOrder) -> bool:
        let prev: i8 = compiler_intrinsic("atomic_cmpxchg",
            &mut self.value, expected as i8, desired as i8,
            success_order, failure_order)
        return prev == expected as i8

    pub fn swap(self: &mut AtomicBool, val: bool, order: MemoryOrder) -> bool:
        // intrinsic: LLVM `atomicrmw xchg i8* %ptr, i8 %val acqrel`
        let prev: i8 = compiler_intrinsic("atomic_rmw", "xchg", &mut self.value, val as i8, order)
        return prev != 0

impl AtomicI64:
    pub fn new(initial: i64) -> AtomicI64:
        return AtomicI64 { value: initial }

    pub fn load(self: &AtomicI64, order: MemoryOrder) -> i64:
        return compiler_intrinsic("atomic_load", &self.value, order)

    pub fn store(self: &mut AtomicI64, val: i64, order: MemoryOrder):
        compiler_intrinsic("atomic_store", &mut self.value, val, order)

    pub fn fetch_add(self: &mut AtomicI64, val: i64, order: MemoryOrder) -> i64:
        return compiler_intrinsic("atomic_rmw", "add", &mut self.value, val, order)

    pub fn fetch_sub(self: &mut AtomicI64, val: i64, order: MemoryOrder) -> i64:
        return compiler_intrinsic("atomic_rmw", "sub", &mut self.value, val, order)

    pub fn fetch_and(self: &mut AtomicI64, val: i64, order: MemoryOrder) -> i64:
        return compiler_intrinsic("atomic_rmw", "and", &mut self.value, val, order)

    pub fn fetch_or(self: &mut AtomicI64, val: i64, order: MemoryOrder) -> i64:
        return compiler_intrinsic("atomic_rmw", "or", &mut self.value, val, order)

    pub fn fetch_xor(self: &mut AtomicI64, val: i64, order: MemoryOrder) -> i64:
        return compiler_intrinsic("atomic_rmw", "xor", &mut self.value, val, order)

    pub fn compare_exchange(self: &mut AtomicI64, expected: i64, desired: i64,
                            success_order: MemoryOrder, failure_order: MemoryOrder) -> (bool, i64):
        let prev: i64 = compiler_intrinsic("atomic_cmpxchg",
            &mut self.value, expected, desired, success_order, failure_order)
        return (prev == expected, prev)

    pub fn swap(self: &mut AtomicI64, val: i64, order: MemoryOrder) -> i64:
        return compiler_intrinsic("atomic_rmw", "xchg", &mut self.value, val, order)

impl AtomicU64:
    // Mirrors AtomicI64 with u64 type
    pub fn new(initial: u64) -> AtomicU64
    pub fn load(self: &AtomicU64, order: MemoryOrder) -> u64
    pub fn store(self: &mut AtomicU64, val: u64, order: MemoryOrder)
    pub fn fetch_add(self: &mut AtomicU64, val: u64, order: MemoryOrder) -> u64
    pub fn fetch_sub(self: &mut AtomicU64, val: u64, order: MemoryOrder) -> u64
    pub fn compare_exchange(self: &mut AtomicU64, expected: u64, desired: u64,
                            success_order: MemoryOrder, failure_order: MemoryOrder) -> (bool, u64)
    pub fn swap(self: &mut AtomicU64, val: u64, order: MemoryOrder) -> u64

// Spin-loop hint for CAS spinning
pub fn spin_loop_hint():
    #[cfg(target_arch = "x86_64")]
    unsafe asm("pause")  // equivalent to _mm_pause() / __asm volatile("pause")
    #[cfg(target_arch = "aarch64")]
    unsafe asm("yield")  // equivalent to __asm volatile("yield")
```

**ABI Details:**
- `AtomicBool` → LLVM `{ i8 }`, aligned 1. On x86: `lock cmpxchg byte [...], ...`
- `AtomicI64` → LLVM `{ i64 }`, aligned 8. On x86: `lock xaddq`, `lock cmpxchgq`, `mfence`
- `AtomicU64` → LLVM `{ i64 }`, same as `AtomicI64`
- `load(Relaxed)` → plain `mov` (no fence)
- `load(Acquire)` → `mov` + acquire fence on ARM64; plain `mov` on x86 (acquire is implicit for loads)
- `store(Release)` → release fence + `mov` on ARM64; plain `mov` on x86 (release is implicit for stores on x86, but compiler barrier needed)
- `fetch_add` → `lock xadd` on x86; LLVM `atomicrmw add` on ARM64
- `compare_exchange` → `lock cmpxchg` on x86; LLVM `cmpxchg` on ARM64
- `spin_loop_hint()` → `pause` on x86 (improves power/performance in spin-wait loops); `yield` on ARM64

**Testing (Chunk 11):**

Snap source tests: `tests/std/atomic_test.snap` (see Section 6.9)

Binary verification:
```
snap build -O2 tests/std/atomic_test.snap -o /tmp/atomic_test
/tmp/atomic_test

# Verify hardware atomic instructions on x86:
objdump -d /tmp/atomic_test | grep -E "lock cmpxchg|lock xadd|mfence|xchg"
# Expected: at least one of:
#   lock xaddq  - for fetch_add
#   lock cmpxchgq - for compare_exchange
#   xchg (implicit lock on x86) - for swap
#   mfence - for SeqCst store (or xchg)

# Verify NO mutex calls in atomic functions:
objdump -d /tmp/atomic_test | grep "call.*pthread_mutex"
# Expected: empty — atomics are truly lock-free

# Verify memory ordering:
# CAS with AcqRel should generate:
#   lock cmpxchgq %rdx, (%rdi)  # lock prefix provides full barrier
# No additional mfence needed on x86

# Thread safety test with multiple threads:
/tmp/atomic_test  # should complete without deadlock

# ARM64 verification (if cross-compiling or on Apple Silicon):
# objdump -d /tmp/atomic_test | grep -E "ldaxr|stlxr|casp"
# Expected: load-acquire exclusive / store-release exclusive for CAS

# C transpilation verification:
snapc --emit-c tests/std/atomic_test.snap -o /tmp/atomic_test.c
gcc -Wall -Werror -lpthread -o /tmp/atomic_test_c /tmp/atomic_test.c
/tmp/atomic_test_c  # should exit 0
```

---

### Chunk 12: Formatting, Printing & Integration Polish

**Goal:** Provide `fmt::format` for string interpolation, `print`/`println` convenience, and a performance benchmark suite comparing against equivalent C code. This chunk integrates all previous modules into a cohesive standard library.

**Compiler Dependencies Required:**
- All previous chunks
- Variadic-like formatting (or use slice-of-arguments pattern)
- `to_string` trait / compile-time reflection for formatting
- Benchmark harness (millisecond/microsecond timing)

**Source Files:**

`stdlib/fmt/format.snap`:
```snap
use std.core.slice::Slice
use std.str.string::String
use std.sys.syscall::*   // for print/println (or use std.sys.stdio)

pub type FormatArg = union:
    int: i64
    uint: u64
    string: &Slice[u8]
    char: u8
    bool: bool

pub fn format(template: &Slice[u8], args: &Slice[FormatArg]) -> String:
    let result = String::new()
    let mut arg_index = 0
    let mut i = 0
    while i < template.len():
        if template[i] == '{' && (i + 1) < template.len() && template[i + 1] == '}':
            if arg_index >= args.len():
                panic(FormatError)
            let arg = args[arg_index]
            arg_index += 1
            match arg:
                int v -> append_int(&mut result, v)
                uint v -> append_uint(&mut result, v)
                string v -> result.push_str(v)
                char v -> result.push_char(v)
                bool v -> append_bool(&mut result, v)
            i += 2
        else:
            result.push_char(template[i])
            i += 1
    return result

pub fn println(args: &Slice[u8]):
    syscall(SYS_write, STDOUT_FILENO as usize, args.as_ptr() as usize, args.len(), 0, 0, 0)
    syscall(SYS_write, STDOUT_FILENO as usize, "\n" as *u8, 1, 0, 0, 0)
    discard

pub fn print(args: &Slice[u8]):
    syscall(SYS_write, STDOUT_FILENO as usize, args.as_ptr() as usize, args.len(), 0, 0, 0)
    discard

// Internal: append integer to string
fn append_int(s: &mut String, val: i64):
    if val == 0:
        s.push_char('0')
        return
    let mut v = val
    if v < 0:
        s.push_char('-')
        v = -v
    append_uint(s, v as u64)

// Internal: append unsigned integer
fn append_uint(s: &mut String, val: u64):
    if val == 0:
        return
    let mut buf: Array[u8, 20]  // max 20 digits for u64
    let mut i = 20
    let mut v = val
    while v > 0:
        i -= 1
        buf[i] = '0' + (v % 10) as u8
        v /= 10
    s.push_str(Slice::from_array(&buf).subslice(i, 20))

fn append_bool(s: &mut String, val: bool):
    if val:
        s.push_str(Slice::from_array(&Array::new(['t', 'r', 'u', 'e'])))
    else:
        s.push_str(Slice::from_array(&Array::new(['f', 'a', 'l', 's', 'e'])))
```

`stdlib/fmt/bench.snap` — Performance benchmark suite:
```snap
// Performance comparison: Snap format vs C snprintf
// This file is NOT a test — it is a benchmark driver

pub fn bench_format_int():
    let iterations = 1000000
    let start = clock_monotonic()
    for i in 0..iterations:
        let s = fmt::format("{}", [FormatArg { int: i % 100000 }])
        discard s.len()
    let elapsed = clock_monotonic() - start
    print("fmt::format int: {} ns/iter\n".format([FormatArg { int: elapsed / iterations }]))

pub fn bench_format_str():
    let template = String::from_str("hello {} world {}")
    let name = String::from_str("snap")
    let iterations = 1000000
    let start = clock_monotonic()
    for i in 0..iterations:
        let args = Array::new([
            FormatArg { string: name.as_slice() },
            FormatArg { int: i % 1000 }
        ])
        let s = fmt::format(template.as_slice(), Slice::from_array(&args))
        discard s.len()
    let elapsed = clock_monotonic() - start
    print("fmt::format string: {} ns/iter\n".format([FormatArg { int: elapsed / iterations }]))

// Equivalent C benchmark for comparison (runs separately via FFI or subprocess):
//   extern fn c_snprintf_bench(iterations: usize) -> f64
//   let c_time = c_snprintf_bench(iterations)
//   print("C snprintf: {} ns/iter (ratio: {})\n",
//         .[FormatArg { int: c_time as i64 },
//           FormatArg { int: (c_time > 0 ? elapsed / c_time : 0) as i64 }])
```

**ABI Details:**
- `FormatArg` → LLVM `{ i64, [24 x i8] }` (discriminant + union), or LLVM `{ i64, i64, i64 }` for small union
  - Discriminant at offset 0 (i64), value at offset 8
  - Variants: 0=int, 1=uint, 2=string pointer+len (2 × i64), 3=char, 4=bool
  - Actually, a cleaner ABI: `FormatArg` is passed as a struct by pointer (sret or byval)
- `format()` returns a `String` via return-value optimization (or sret for large returns)
- `append_int` → division by 10 uses LLVM's `udiv` (which optimizes to multiply + shift for constant divisors)
- Integer-to-string conversion: no libc `sprintf` call — pure register operations

**Testing (Chunk 12):**

Snap source tests: `tests/std/fmt_test.snap` (see Section 6.10)

Binary verification:
```
snap build -O2 tests/std/fmt_test.snap -o /tmp/fmt_test
/tmp/fmt_test
# Expected output:
#   hello world

snap build -O2 stdlib/fmt/bench.snap -o /tmp/fmt_bench
/tmp/fmt_bench
# Expected: performance numbers within 2x of equivalent C snprintf

# Verify NO libc formatting calls:
objdump -d /tmp/fmt_test | grep "call.*sprintf\|call.*printf\|call.*snprintf"
# Expected: empty

# Verify integer-to-string conversion:
objdump -d /tmp/fmt_test | grep "div\|idiv"
# Expected: unsigned division by 10 (udiv) for digit extraction

# End-to-end integration test:
snap build -O2 <<EOF
    use std.fmt.format::print
    use std.sync.thread::Thread
    use std.sync.mutex::Mutex

    let counter = Mutex::new(0)
    let threads: Array[Thread, 4]
    for i in 0..4:
        threads[i] = Thread::spawn(fn ():
            for j in 0..1000:
                let mut guard = counter.lock()
                *guard += 1
        )
    for i in 0..4:
        threads[i].join()
    print("counter = {}\n".format(*counter.lock()))
    // Expected: counter = 4000
EOF
# Expected: zero crashes, correct output

# C transpilation verification:
snapc --emit-c tests/std/fmt_test.snap -o /tmp/fmt_test.c
gcc -Wall -Werror -o /tmp/fmt_test_c /tmp/fmt_test.c
/tmp/fmt_test_c  # should print "hello\nworld\n"
```

---

## 8. Chunk Dependency Graph

```
Chunk 1 (Core Primitives)
    ↓
Chunk 2 (Memory Allocator)
    ↓
Chunk 3 (String Heap w/ ARC)  ← also depends on Chunk 1 for Slice
    ↓
Chunk 4 (String SSO)          ← depends on Chunk 3
    ↓
Chunk 5 (Owned Variants)      ← depends on Chunks 1-4 (replaces ARC with direct ownership)
    ↓
Chunk 6 (Extern & Dynamic)     ← depends on Chunks 1-2
    ↓
Chunk 7 (Syscall Layer)        ← depends on Chunk 1 for ffi types
    ↓
Chunk 8 (File I/O)            ← depends on Chunks 1, 3, 7
    ↓
Chunk 9 (Thread)              ← depends on Chunks 1, 2
    ↓
Chunk 10 (Mutex)              ← depends on Chunks 1, 2, 9 (for testing)
    ↓
Chunk 11 (Atomics)            ← depends on Chunks 1, 9 (for testing)
    ↓
Chunk 12 (Formatting)         ← depends on Chunks 1, 3, 8
```

Parallelization opportunities:
- Chunks 5 and 7 can be implemented in parallel once Chunks 1-4 are done
- Chunks 6 and 7 can be implemented in parallel (no dependency)
- Chunks 9 and 10 can be implemented in parallel once Chunks 1-2 are done
- Chunk 11 depends only on Chunk 1 + compiler atomic support — can start early

---

## 9. Compiler Capability Checklist per Chunk

| Capability | Chunk 1 | Chunk 2 | Chunk 3 | Chunk 4 | Chunk 5 | Chunk 6 | Chunk 7 | Chunk 8 | Chunk 9 | Chunk 10 | Chunk 11 | Chunk 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Generics `<T>` | ✓ | | ✓ | ✓ | ✓ | | | ✓ | ✓ | ✓ | | ✓ |
| Const generics `<N: usize>` | ✓ | | | | | | | | | | | |
| Fat pointer codegen | ✓ | | | | | | | | | | | |
| Intrinsic recognition | ✓ | | ✓ | ✓ | | ✓ | | | | | ✓ | |
| `extern` FFI | | ✓ | | | | | ✓ | ✓ | ✓ | ✓ | | |
| Drop glue (compiler-inserted) | | ✓ | ✓ | ✓ | ✓ | | ✓ | ✓ | ✓ | ✓ | | |
| ARC intrinsics (retain/release) | | | ✓ | ✓ | | | | | | | | |
| `alloc`/`dealloc` integration | | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ | | | | |
| `asm()` blocks | | | | | | | ✓ | | | | | ✓ |
| `#[cfg]` conditional compilation | | | | | | | ✓ | ✓ | | | ✓ | ✓ |
| Closure codegen (thunk) | | | | | | | | | ✓ | | | |
| `Deref` trait | | | | | | | | | | ✓ | | |
| Atomic LLVM intrinsics | | | | | | | | | | | ✓ | |
| Send/Sync auto-traits | | | | | | | | | ✓ | ✓ | | |
| `extern from` parsing | | | | | | ✓ | | | | | | |
| RTTI (type_id / type_name) | | | | | | ✓ | | | | | | |

---

## 10. "Stdlib Ready" Milestone Checklist

Use this checklist to determine when the Snap standard library is "ready" for production use.

### Memory & Data
- [ ] `Slice[T]` allocates zero heap memory
- [ ] `Slice[T]` passes as two registers in all ABI positions (argument, return, field)
- [ ] Bounds checking can be disabled via `unsafe` block
- [ ] `Array[T, N]` compiles to identical assembly as C `T arr[N]`
- [ ] `alloc`/`dealloc` integration with ownership model eliminates use-after-free
- [ ] `copy_nonoverlapping` maps to `@llvm.memcpy` (no function call)
- [ ] Valgrind-clean all test runs (zero leaks, zero invalid accesses)
- [ ] **ARC verification:** retain/release pairs balance (refcounts reach zero at scope exit)
- [ ] **ARC verification:** atomic refcount operations (`lock xadd`, `atomicrmw`) present in clone/drop
- [ ] **OwnedArray/OwnedSlice** produce zero atomic instructions (verified by disassembly)

### String
- [ ] Heap-allocated String ops work correctly (push, append, slice, clear)
- [ ] SSO strings (≤22 bytes) incur zero heap allocations
- [ ] SSO transitions transparently to heap when exceeded
- [ ] String `drop` frees heap memory (in valgrind: zero leaks)
- [ ] String `drop` with shared ARC: decrements refcount, frees only when zero
- [ ] String `clone` with ARC: retains (increments refcount), no deep copy
- [ ] String concatenation within 2× of C `memcpy` + `realloc` performance
- [ ] String slice creates `&Slice[u8]` borrow (no copy)
- [ ] **OwnedString** clone performs deep copy (no ARC), drop calls free directly

### Concurrency
- [ ] `Thread::spawn` calls `pthread_create` directly (verified in disassembly)
- [ ] Move semantics prevent cross-thread use-after-free (verified by compiler rejection)
- [ ] `Mutex::lock` returns a guard that auto-unlocks on drop
- [ ] `Mutex` prevents data races (verified by ThreadSanitizer: zero warnings)
- [ ] Atomics generate `lock cmpxchg` / `lock xadd` on x86 (no mutex calls)
- [ ] Atomic operations are truly lock-free (verified by disassembly)
- [ ] `spin_loop_hint()` generates `pause` on x86, `yield` on ARM64

### System Interface
- [ ] `syscall()` generates single `syscall` instruction (no PLT/GOT)
- [ ] `File::open`/`read`/`write`/`close` call kernel directly (libc not involved)
- [ ] File descriptor auto-closes on `File` drop
- [ ] `print`/`println` write directly to fd 1 with no buffering layer

### Formatting
- [ ] `fmt::format` produces correct output for int, uint, string, char, bool
- [ ] Integer formatting within 2× of C `snprintf` performance
- [ ] No libc formatting calls (no `sprintf`, `printf`, `snprintf`)

### Compilation & Integration
- [ ] Full end-to-end program compiles and runs using all stdlib modules
- [ ] Cross-platform: Linux x86_64 and macOS ARM64 produce correct code
- [ ] Static linking: stdlib adds zero bytes when no stdlib functions are used
- [ ] `std.core`, `std.sync`, `std.sys`, `std.str`, `std.fmt` modules are importable
- [ ] `std.core.dynamic` module (type_id, type_name, is_type, Any) compiles and passes tests
- [ ] All 14 test suites pass (core, mem, str_basic, str_sso, owned, dynamic, syscall, io, thread, mutex, atomic, fmt)
- [ ] Benchmark suite shows ≤10% overhead vs equivalent hand-written C
- [ ] C ABI compatibility verified: all struct layouts match C `sizeof`/`alignof`
- [ ] **C transpilation:** `snapc --emit-c` output compiles with `gcc -Wall -Werror` for all tests
- [ ] **C transpilation:** emitted C binaries produce identical output to native Snap binaries
- [ ] **`extern from` support:** users can import C libraries (e.g. pthread, socket, OpenSSL) via `extern from` blocks
- [ ] Documentation: every public function has a doc comment with examples
