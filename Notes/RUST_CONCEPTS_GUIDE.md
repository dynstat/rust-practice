# Complete Guide to Core Rust Concepts (Based on This Repository)

This guide explains the Rust concepts used across this repository in a clear, step-by-step way—with zero hand-waving and complete working examples. Every section connects directly to the files in `src/` and `demo.rs`, and fills in any related ideas (like `Fn`/`FnMut`/`FnOnce`, `impl` vs `dyn`, lifetimes, and `async`/`await` with `tokio`).

---

## 1. Repository Concept Map

| File | Main Concepts Demonstrated |
| :--- | :--- |
| `demo.rs`, `demo.ll`, `demo.s` | Traits, static dispatch (monomorphization) vs dynamic dispatch (`&dyn Trait` + vtables) |
| `src/main.rs` | Modules (`mod`/`use`), arrays, enums, `match`, closures, `Filter` logger composition |
| `src/utils/test_closure.rs` | Traits (`Logger`), unit structs (`StderrLogger`), generic structs (`Filter<L, P>`), `impl` blocks, `where` clauses, `Fn` bounds |
| `src/utils/checktypes.rs` | Enums vs generics vs traits (`TypeAction`) vs runtime reflection (`&dyn Any`, `TypeId`) |
| `src/utils/array.rs` | Multiple traits (`ModifiableArray`, `SupportedType`), associated functions (`Self`-less trait methods), `'static` bounds, `HashMap`, `Vec` |
| `src/utils/file_handling.rs` & `src/bin/prac.rs` | `Result<T, E>`, the `?` operator, `match` error handling, `Box<dyn std::error::Error>` |
| `src/bin/trait-bound.rs` | Generic structs (`Dog<T>`, `Bird<T>`), default trait methods, overriding, why traits only expose methods (not fields) |
| `src/bin/closures_test.rs` | Closure capturing & ownership (`drop(v)` making a closure `FnOnce`) |
| `src/bin/closures_returning.rs` | Returning closures with `impl Fn(...)` vs `impl FnOnce(...)`, `move` closures |
| `src/bin/lifetime_closures_advanced.rs` | Higher-Rank Trait Bounds (`for<'a>`), `impl Fn + 'a`, `Box<dyn Fn + 'a>` |
| `src/bin/lifetimes_1.rs` & `lifetimes_2.rs` | Struct lifetimes (`'a`), method borrow lifetimes (`'b`), subtyping (`'a: 'b`) |
| `src/bin/iter-prac.rs` & `iterator_test1.rs` | Iterators (`.iter()`, `.iter_mut()`), `Option::as_ref()` / `as_deref()` / `as_deref_mut()`, `Box<T>` |
| `src/bin/server.rs`, `client.rs`, `simple_tcp_*.rs` | TCP networking (`TcpListener`, `TcpStream`), OS threads (`std::thread::spawn`), `move`/ownership across threads |
| `Cargo.toml` | `edition = "2024"`, `tokio` dependency (ready for `async`/`.await`) |

---

## 2. Ownership, Borrowing, and Slices (The Foundation)

Everything in Rust—traits, closures, lifetimes, and async—rests on **three ownership rules**:

1. Every value has **one owner** (a variable).
2. When the owner goes out of scope, the value is **dropped** (freed).
3. You can either **move** ownership, or **borrow** it via references.

### Move vs `Copy`

Simple stack-only values (like `i32`, `f64`, `bool`, `char`, and `&T`) implement the `Copy` trait—assigning them copies the bits, so the original variable stays usable.

Heap-owning values (like `String`, `Vec<T>`, `Box<T>`) do **not** implement `Copy`—assigning or passing them by value **moves** ownership:

```rust
fn main() {
    // Copy type (i32)
    let x = 10;
    let y = x; // copied!
    println!("x = {}, y = {}", x, y); // both valid

    // Move type (String)
    let s1 = String::from("hello");
    let s2 = s1; // moved! s1 no longer owns anything
    // println!("{}", s1); // ERROR: borrow of moved value: `s1`
    println!("{}", s2);
}
```

### Borrowing Rules (`&T` vs `&mut T`)

Instead of moving ownership, you can lend a reference:
- **Immutable borrow (`&T`)**: Read-only. You can have **many** `&T` at the same time.
- **Mutable borrow (`&mut T`)**: Read-write. You can have **only one** `&mut T` at a time, and **no** `&T` while it exists.

Think of it as: **many readers OR one writer, never both at once.**

### Partial Moves and `as_ref()` / `as_deref()` (from `src/bin/iter-prac.rs`)

If a struct holds `Option<Box<LList>>` and you call `.unwrap()` directly, you **move** the field out of the struct, leaving the struct partially uninitialized (invalid to use as a whole).

`as_ref()`, `as_deref()`, and `as_deref_mut()` let you **borrow** inside the `Option` instead of moving out of it:

```rust
#[derive(Debug)]
struct Node {
    data: i32,
    next: Option<Box<Node>>,
}

fn main() {
    let mut head = Node {
        data: 100,
        next: Some(Box::new(Node { data: 99, next: None })),
    };

    // Borrow immutably through Option<Box<Node>> -> Option<&Node>
    let next_val = head.next.as_deref().map(|n| n.data);
    println!("Next value: {:?}", next_val); // Some(99)

    // Borrow mutably through Option<Box<Node>> -> Option<&mut Node>
    head.next.as_deref_mut().map(|n| n.data *= 2);

    // `head` is still completely intact and usable!
    println!("Head is still valid: {:?}", head);
}
```

- `Option<T>::as_ref()` turns `&Option<T>` into `Option<&T>`.
- `Option<Box<T>>::as_deref()` turns `&Option<Box<T>>` into `Option<&T>` (automatically dereferencing the `Box`).
- `Option<Box<T>>::as_deref_mut()` turns `&mut Option<Box<T>>` into `Option<&mut T>`.

---

## 3. Structs, Enums, Pattern Matching, and Error Handling

### Struct Forms Used in This Repo

1. **Standard Struct** (named fields):
   ```rust
   struct Dog<T> {
       name: T,
       legs: i32,
   }
   ```
2. **Unit Struct** (zero size, no fields—great for stateless trait implementations like `StderrLogger` in `src/utils/test_closure.rs`):
   ```rust
   pub struct StderrLogger;
   ```
3. **Generic Struct** (`Filter<L, P>` in `src/utils/test_closure.rs`):
   Holds any logger type `L` and any predicate closure type `P`.

### Enums Carrying Data (from `src/utils/checktypes.rs` and `src/utils/array.rs`)

Unlike C/Java enums that are just integers, each Rust enum variant can carry different types of data:

```rust
pub enum ModArrResult<T> {
    ModifiedValues(std::collections::HashMap<usize, T>),
    NewArray(Vec<T>),
    Error(String),
}
```

You handle every variant safely with `match`:

```rust
match result {
    ModArrResult::ModifiedValues(map) => println!("Changed: {:?}", map),
    ModArrResult::NewArray(arr) => println!("Copied: {:?}", arr),
    ModArrResult::Error(msg) => println!("Error: {}", msg),
}
```

### Error Handling: `Result<T, E>` and the `?` Operator (from `src/utils/file_handling.rs`)

Rust has no exceptions. Recoverable failures return `Result<T, E>`:
- `Ok(value)` on success
- `Err(error)` on failure

The `?` operator means: *"If `Ok(v)`, unwrap `v` and keep going. If `Err(e)`, immediately return `Err(e)` from the current function."*

```rust
use std::fs;
use std::io::Read;

// Verbose match version
fn read_explicit(path: &str) -> Result<String, std::io::Error> {
    let mut file = match fs::File::open(path) {
        Ok(f) => f,
        Err(e) => return Err(e),
    };
    let mut contents = String::new();
    match file.read_to_string(&mut contents) {
        Ok(_) => Ok(contents),
        Err(e) => Err(e),
    }
}

// Clean `?` version (exact same logic!)
fn read_clean(path: &str) -> Result<String, std::io::Error> {
    let mut file = fs::File::open(path)?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}
```

When a function can fail with **different** error types (e.g., I/O + parsing), `Box<dyn std::error::Error>` (seen in `src/bin/prac.rs`) acts as a catch-all error type:

```rust
type MyResult<T> = Result<T, Box<dyn std::error::Error>>;

fn parse_port_from_file(path: &str) -> MyResult<u16> {
    let text = std::fs::read_to_string(path)?; // std::io::Error -> Box<dyn Error>
    let port: u16 = text.trim().parse()?;      // ParseIntError -> Box<dyn Error>
    Ok(port)
}
```

---

## 4. Traits and `impl` Blocks

A **trait** defines a shared capability (a contract of methods/types/constants) that any type can implement. It is similar to an interface in Go/Java/TypeScript, with some key Rust superpowers.

### Important Rule: Traits Define Behavior, Not Fields

From `src/bin/trait-bound.rs`:

```rust
fn print_desc<T>(animal: &T)
where
    T: Description,
{
    // println!("{}", animal.legs); // ERROR! Rust only knows T implements Description.
    println!("{}", animal.get_desc()); // OK! get_desc() is part of the trait.
}
```

Inside a generic function bounded by a trait, Rust **only** knows what the trait guarantees—never the concrete struct's fields.

### Defining and Implementing a Trait

```rust
pub trait Logger {
    fn log(&self, verbosity: u8, message: &str);
}

pub struct StderrLogger;

impl Logger for StderrLogger {
    fn log(&self, verbosity: u8, message: &str) {
        eprintln!("verbosity={verbosity}: {message}");
    }
}
```

### The Two Kinds of `impl` Blocks

1. **Inherent `impl` (`impl Type`)**: Methods and constructors belonging directly to the type itself.
   ```rust
   impl<L, P> Filter<L, P>
   where
       L: Logger,
       P: Fn(u8, &str) -> bool,
   {
       // Associated function (constructor) — no `self` parameter, called as Filter::new(...)
       pub fn new(inner: L, predicate: P) -> Self {
           Self { inner, predicate }
       }
   }
   ```
2. **Trait `impl` (`impl Trait for Type`)**: Fulfills a trait's contract for that type.
   ```rust
   impl<L, P> Logger for Filter<L, P>
   where
       L: Logger,
       P: Fn(u8, &str) -> bool,
   {
       fn log(&self, verbosity: u8, message: &str) {
           if (self.predicate)(verbosity, message) {
               self.inner.log(verbosity, message);
           }
       }
   }
   ```

### `Self` vs `self` (and Receivers)

| Syntax | Meaning |
| :--- | :--- |
| `Self` (capital S) | Alias for the **type** being implemented (e.g., `Filter<L, P>`). |
| `self` (no `&`) | Takes **ownership** of the instance (`value.handle()` consumes `value`, as in `TypeAction::handle(self)` in `src/utils/checktypes.rs`). |
| `&self` | **Borrows immutably** (`self.get_desc()` reads without mutating). |
| `&mut self` | **Borrows mutably** (`item.modify_array(i)` mutates in place, as in `src/utils/array.rs`). |
| *(no `self`)* | **Associated function** on the type, called with `::` (e.g., `T::type_name()` or `AppConfig::from_env()`). |

### Default Implementations & Overriding (from `src/bin/trait-bound.rs`)

Traits can provide a default body. Implementors can override it or keep the default with an empty `impl`:

```rust
trait Description {
    fn get_desc(&self) -> String {
        String::from("Default get_desc() called !!")
    }
}

struct Dog { name: String }
struct Bird { name: String }

impl Description for Dog {
    // Overrides default
    fn get_desc(&self) -> String {
        format!("Dog: {}", self.name)
    }
}

impl Description for Bird {
    // Uses default implementation!
}
```

### Trait Bounds: Inline vs `where` Clauses

These two are identical—`where` is just cleaner when bounds get long:

```rust
// Inline bound
fn print_1<T: Description + std::fmt::Debug>(item: &T) { ... }

// `where` clause (preferred for multiple/complex bounds, as in src/utils/array.rs)
fn print_2<T>(item: &T)
where
    T: Description + std::fmt::Debug,
{ ... }
```

### Related Trait Concepts You Should Know

1. **Associated Types vs Generic Traits**:
   - Generic trait (`trait From<T>`): A single type can implement it **multiple times** for different `T` (e.g., `String` implements `From<&str>` and `From<Box<str>>`).
   - Associated type (`trait Iterator { type Item; }`): A type can implement it **only once**, fixing one output type `Item`.
2. **Supertraits (`trait Child: Parent`)**:
   Saying `trait PrettyPrint: Display` means any type implementing `PrettyPrint` *must* also implement `Display`. Inside `PrettyPrint`'s methods, you can use `Display` methods on `self`.
3. **Blanket Implementations**:
   You can implement a trait for **all** types that satisfy another trait:
   ```rust
   trait Loud {
       fn shout(&self);
   }
   impl<T: std::fmt::Display> Loud for T {
       fn shout(&self) {
           println!("{}!!!", self);
       }
   }
   ```
   Now `i32`, `String`, `&str`, etc. all automatically have `.shout()`!
4. **The Orphan Rule**:
   You can implement a trait for a type **only if** either the trait OR the type is defined in *your* crate. You cannot implement `std::fmt::Display` for `Vec<i32>` directly because both belong to `std`. (Workaround: wrap it in a tuple struct, `struct MyVec(Vec<i32>);`).
5. **Derive Macros (`#[derive(...)]`)**:
   Automatically generate boilerplate trait impls like `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, `Default`.
6. **Built-in Marker Traits**:
   Traits with no methods that tell the compiler important guarantees:
   - `Sized`: Size is known at compile time (all generic `T` have `T: Sized` implicitly unless you opt out with `T: ?Sized`).
   - `Copy`: Can be duplicated by bitwise copy instead of moving.
   - `Send`: Safe to transfer ownership to another thread.
   - `Sync`: Safe to share `&T` across multiple threads (`T` is `Sync` iff `&T` is `Send`).

---

## 5. Static Dispatch (`<T: Trait>` / `impl Trait`) vs Dynamic Dispatch (`dyn Trait`)

This is the exact topic of `demo.rs` (and compiled in `demo.ll` / `demo.s`).

Suppose we have:

```rust
pub trait MyTrait {
    fn do_work(&self) -> i32;
}

impl MyTrait for i32 {
    fn do_work(&self) -> i32 { *self * 2 }
}

impl MyTrait for f64 {
    fn do_work(&self) -> i32 { *self as i32 * 3 }
}
```

There are **two ways** to write a function that accepts "anything implementing `MyTrait`":

### 1. Static Dispatch (Generics / Monomorphization)

```rust
pub fn process_generic<T: MyTrait>(val: T) -> i32 {
    val.do_work()
}
```

**What the compiler actually does:**
At compile time, Rust sees `process_generic(10_i32)` and `process_generic(10.0_f64)`. It **duplicates** `process_generic` into two completely separate concrete functions in machine code—one specialized for `i32`, one for `f64`!

You can literally see this in `demo.ll` (lines 83–95):
- `_ZN4demo15process_generic...E()` for `i32` (returns `20`)
- `_ZN4demo15process_generic...E()` for `f64` (returns `30`)

**Pros & Cons:**
- **Fastest possible execution**: Direct function call (and usually inlined!). Zero pointer indirection.
- **Larger binary size** ("code bloat") if instantiated with dozens of large generic types.
- **Homogeneous only**: A `Vec<T>` can only hold **one** concrete type `T` at a time.

### 2. Dynamic Dispatch (`&dyn MyTrait` / `Box<dyn MyTrait>`)

```rust
pub fn process_dynamic(val: &dyn MyTrait) -> i32 {
    val.do_work()
}
```

**What the compiler actually does:**
There is **only one** `process_dynamic` function in the binary! When you pass `&10_i32` or `&10.0_f64`, Rust passes a **Fat Pointer** (2 machine pointers, 16 bytes on 64-bit systems):

```text
&dyn MyTrait (Fat Pointer)
+--------------------+--------------------+
|  data_ptr          |  vtable_ptr        |
|  -> points to 10   |  -> points to      |
+--------------------+     MyTrait vtable +
                           for i32        |
                           [drop, size,   |
                            align,        |
                            do_work fn]   |
                           +--------------+
```

Look at `demo.ll` lines 75–80:
```llvm
define internal fastcc noundef i32 @demo::process_dynamic(ptr %val.0, ptr %val.1) {
  %0 = getelementptr inbounds nuw i8, ptr %val.1, i64 24  ; offset 24 in vtable = do_work!
  %1 = load ptr, ptr %0                                   ; load function pointer
  %_0 = tail call noundef i32 %1(ptr %val.0)              ; call do_work(data_ptr)
  ret i32 %_0
}
```
`%val.0` is the data pointer, `%val.1` is the vtable pointer (`@vtable.1` for `i32`, `@vtable.2` for `f64`). At runtime, it reads the function pointer from the vtable and calls it!

**Pros & Cons:**
- **Heterogeneous collections**: You can put mixed types in one `Vec`:
  ```rust
  let items: Vec<Box<dyn MyTrait>> = vec![Box::new(10_i32), Box::new(10.0_f64)];
  for item in &items {
      println!("{}", item.do_work());
  }
  ```
- **Smaller binary & faster compile times**: Only one copy of `process_dynamic`.
- **Tiny runtime cost**: One extra pointer lookup through the vtable, and the compiler generally cannot inline across dynamic calls.

### `impl Trait`: Two Totally Different Meanings Depending on Position!

Beginners often get confused by `impl Trait`. Its meaning flips depending on whether it's an **argument** or a **return type**:

1. **In Argument Position (`fn foo(x: impl MyTrait)`)**:
   - Just shorthand for generics: `fn foo<T: MyTrait>(x: T)`.
   - The **caller** chooses the concrete type (static dispatch).
   - Note: You cannot use turbofish `foo::<i32>(...)` with `impl Trait` arguments.

2. **In Return Position (`fn foo() -> impl MyTrait`)**:
   - Means *"I return some single, specific concrete type that implements `MyTrait`, and I won't name it publicly."*
   - The **callee** (function body) chooses the type.
   - **Rule**: Every branch in the function MUST return the **exact same** concrete type!
     ```rust
     // VALID: always returns i32
     fn always_int() -> impl MyTrait { 42_i32 }

     // INVALID: cannot return i32 in one branch and f64 in another!
     // fn maybe_int(flag: bool) -> impl MyTrait {
     //     if flag { 42_i32 } else { 3.14_f64 } // COMPILE ERROR!
     // }

     // FIX when returning different concrete types: use Box<dyn Trait> (or an enum)
     fn maybe_int(flag: bool) -> Box<dyn MyTrait> {
         if flag { Box::new(42_i32) } else { Box::new(3.14_f64) }
     }
     ```
   - Return-position `impl Trait` is essential for **returning closures** (because closure types have no name you can write!) and is what **`async fn` desugars to**.

### Dyn-Compatibility (Formerly "Object Safety")

Not every trait can be turned into `dyn Trait`. To build a vtable, Rust requires that every method on the trait (unless marked `where Self: Sized`) obeys rules such as:
- Does **not** return `Self` (because the caller doesn't know how big `Self` is!).
- Has **no** generic type parameters on the method (e.g., `fn foo<U>(&self, u: U)` would need infinitely many vtable slots).
- Takes a receiver (`&self`, `&mut self`, `self: Box<Self>`, etc.) — associated functions without `self` (like `SupportedType::type_name()` in `src/utils/array.rs`) cannot be called through `dyn SupportedType`.

---

## 6. Closures and `fn`, `Fn`, `FnMut`, `FnOnce`

This topic causes more confusion than almost anything else in Rust, yet the mental model is actually simple once you see what a closure really is.

### What Is a Closure Under the Hood?

A closure `|x| x + n` is **not** a magic runtime object. At compile time, Rust creates a **hidden anonymous struct** containing the captured variables, and implements one or more of the callable traits (`FnOnce`, `FnMut`, `Fn`) for that struct!

```rust
let n = 10;
let add_n = |x: i32| x + n;

// Conceptually, Rust generates something like:
struct __AnonymousClosure<'a> {
    n: &'a i32, // captured by immutable reference!
}
impl<'a> Fn<(i32,)> for __AnonymousClosure<'a> { ... }
```

Because every closure gets its own **unique, unnameable struct type**, two identical-looking closures have **different types**:

```rust
let c1 = |x: i32| x + 1;
let c2 = |x: i32| x + 1;
// c1 and c2 do NOT have the same type!
```

### `fn` (Lowercase) vs `Fn` / `FnMut` / `FnOnce` (Uppercase)

| Item | What it is | Can it capture outer variables? |
| :--- | :--- | :--- |
| **`fn(i32) -> i32`** | A **concrete function pointer** type (just a memory address, 1 pointer wide). | **No.** Works for named `fn`s and *non-capturing* closures (`\|x\| x + 1`). |
| **`Fn` / `FnMut` / `FnOnce`** | **Traits** implemented by closures *and* by `fn` pointers. | **Yes.** Can capture outer variables by `&T`, `&mut T`, or value `T`. |

Key fact: **Every `fn` pointer automatically implements `Fn`, `FnMut`, and `FnOnce`!** So any function expecting `F: Fn(i32) -> i32` can take either a closure *or* a plain function name.

```rust
fn add_one(x: i32) -> i32 { x + 1 }

fn apply(f: impl Fn(i32) -> i32, val: i32) -> i32 {
    f(val)
}

fn main() {
    let offset = 5;
    println!("{}", apply(add_one, 10));          // plain `fn` works!
    println!("{}", apply(|x| x + offset, 10));   // capturing closure works!

    // `fn` pointer only accepts non-capturing functions/closures:
    let ptr: fn(i32) -> i32 = |x| x * 2;         // OK (captures nothing)
    // let bad: fn(i32) -> i32 = |x| x + offset; // ERROR! captures `offset`
    println!("{}", ptr(10));
}
```

### How Closures Capture Variables

When a closure uses a variable from its surrounding scope, the compiler automatically chooses the **least restrictive** capture mode that works:

1. **Immutable borrow (`&T`)** — if the closure only reads the variable.
2. **Mutable borrow (`&mut T`)** — if the closure mutates the variable.
3. **Move / Ownership (`T`)** — if the closure moves or drops the variable (e.g., `drop(v)` in `src/bin/closures_test.rs` or returning `x` in `create_closure_that_appends_once` in `src/bin/closures_returning.rs`).

> **Disjoint field capture (Rust 2021 / 2024):** If a closure only reads `user.name`, it captures `&user.name`, not the whole `user` struct!

#### The `move` Keyword

Writing `move |...| ...` forces the closure to **take ownership** of all variables it uses (or copy them if they are `Copy`), even if its body only reads them.

**Why do you need `move`?**
1. **Returning a closure from a function** (`src/bin/closures_returning.rs`): Local variables die when the function returns, so borrowing them would dangle. `move` puts them inside the returned closure.
2. **Spawning threads or async tasks** (`src/bin/server.rs`): The new thread may outlive the current function, so it must own its data (`thread::spawn(move || ...)`).

```rust
// From src/bin/closures_returning.rs:
// `x` is i32 (Copy), moved/copied into the closure so it outlives the function.
fn create_closure_that_adds(x: i32) -> impl Fn(i32) -> i32 {
    move |y| x + y
}
```

> **Note:** `move` controls *how variables enter* the closure (ownership vs borrow). It does **not** automatically make a closure `FnOnce`! As seen above, `create_closure_that_adds` uses `move` AND still implements `Fn` because its body only *reads* `x`.

---

### The Three Closure Traits: `FnOnce`, `FnMut`, `Fn`

Every closure implements `FnOnce`. Depending on what its body does with its captured variables, it may also implement `FnMut` and `Fn`:

```text
          FnOnce  (least restrictive for closure body, most restrictive for caller: can call >= 1 time)
            ^
            |  (every FnMut is also FnOnce)
          FnMut   (can mutate captured vars; caller needs `mut` binding, callable many times)
            ^
            |  (every Fn is also FnMut and FnOnce)
           Fn     (only reads captured vars; callable many times, even concurrently via &self)
```

Think of the hierarchy from **both sides**:

| Trait | Method signature | What the closure body can do | How many times caller can call it |
| :--- | :--- | :--- | :--- |
| **`FnOnce`** | `fn call_once(self, args)` | Can **consume/move/drop** captured variables | **Once** (calling consumes the closure) |
| **`FnMut`** | `fn call_mut(&mut self, args)` | Can **mutate** captured variables (doesn't drop them) | **Many times** (requires `let mut c`) |
| **`Fn`** | `fn call(&self, args)` | Only **reads** captured variables (or captures nothing) | **Many times** (even through `&c` or concurrently) |

#### Complete Working Examples of All Three

**1. `Fn` — Read-only capture (callable many times, no `mut` needed):**
```rust
fn call_twice(f: impl Fn(i32) -> i32) {
    println!("1st: {}, 2nd: {}", f(1), f(2));
}

fn main() {
    let factor = 10;
    let mul = |x| x * factor; // only reads `factor` -> implements Fn (+ FnMut + FnOnce)
    call_twice(mul);
    println!("factor is still here: {}", factor);
}
```

**2. `FnMut` — Mutates captured state (callable many times, requires `mut`):**
```rust
fn call_three_times(mut f: impl FnMut()) {
    f();
    f();
    f();
}

fn main() {
    let mut count = 0;
    // Mutates `count` -> implements FnMut (+ FnOnce), does NOT implement Fn!
    let mut inc = || {
        count += 1;
        println!("count = {}", count);
    };
    inc(); // 1
    call_three_times(inc); // 2, 3, 4
    // After `inc` is no longer used, `count` can be read again:
    println!("final count = {}", count);
}
```

**3. `FnOnce` — Consumes/moves a captured variable (callable only once):**
Look at `src/bin/closures_test.rs` and `src/bin/closures_returning.rs`:
```rust
fn run_once<F: FnOnce()>(f: F) {
    f();
    // f(); // ERROR: use of moved value `f`
}

fn main() {
    let v = vec![1, 2, 3];
    let consume = || {
        println!("{:?}", v);
        drop(v); // consumes `v` -> ONLY implements FnOnce!
    };
    run_once(consume);
    // consume(); // ERROR: value used after move
}
```
And from `src/bin/closures_returning.rs`:
- `move |y| x + &y` moves `x: String` out when adding `&y` (because `String::add(self, &str)` takes `self` by value!), so it is **`impl FnOnce(String) -> String`**.
- `move |y| x.clone() + &y` clones `x` instead of consuming `x`, so `x` stays inside the closure and it becomes **`impl Fn(String) -> String`**!

### Rule of Thumb: What Should You Write in Function Signatures?

- **When ACCEPTING a closure parameter**: Pick the **most permissive** trait your function needs:
  - Only call it once? Accept `FnOnce` (maximum flexibility for callers—accepts `Fn`, `FnMut`, *and* `FnOnce`!).
  - Need to call it multiple times and maybe mutate state? Accept `FnMut` (accepts `Fn` and `FnMut`).
  - Need to call it from `&self` or across threads/concurrently? Accept `Fn` (like `Filter` in `src/utils/test_closure.rs` because `Logger::log(&self, ...)` only has `&self`!).
- **When RETURNING a closure**: Pick the **most capable** trait the closure actually satisfies (`Fn` > `FnMut` > `FnOnce`), so callers have maximum flexibility!

### Returning Closures: `impl Fn` vs `Box<dyn Fn>`

- Use **`-> impl Fn(i32) -> i32`** (static dispatch, zero heap allocation) whenever you return a single closure expression (as in `src/bin/closures_returning.rs`).
- Use **`-> Box<dyn Fn(i32) -> i32>`** (dynamic dispatch, heap allocation) when:
  - You return *different* closures in `if`/`else` branches, OR
  - You store closures in a `Vec<Box<dyn Fn(...)>>` or non-generic struct field.

```rust
fn choose_op(double: bool) -> Box<dyn Fn(i32) -> i32> {
    if double {
        Box::new(|x| x * 2)
    } else {
        Box::new(|x| x + 10)
    }
}
```

### Common Closure Trap: `E0505` (Borrowing and Moving the Same Variable)

Seen in `Notes/RUST_LIFETIMES_1.md`:
```rust
let s = String::from("hello");
let ss = &s; // immutable borrow of `s`
// let c = || {
//     println!("{}", ss); // captures `ss` (borrow of `s`)
//     s                   // tries to move `s`! -> ERROR E0505!
// };
```
If the closure moved `s`, `ss` would point to invalid memory. Fix: either borrow `s` without returning it, drop `ss` and slice `s` inside the closure, or return `s.clone()`.

---

## 7. Iterators (`Iterator`, `.iter()`, `.iter_mut()`, `.into_iter()`)

Seen in `src/bin/iterator_test1.rs`, `src/bin/env_examples.rs`, and `src/utils/array.rs`.

The standard `Iterator` trait is simply:
```rust
pub trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    // Plus 70+ default methods (map, filter, collect, enumerate, fold, ...)
}
```

### The Three Ways to Iterate a Collection (`Vec<T>`)

| Method | Yields | Ownership of Collection | Use When |
| :--- | :--- | :--- | :--- |
| `v.iter()` | `&T` | Borrows immutably (stays usable) | Just reading elements |
| `v.iter_mut()` | `&mut T` | Borrows mutably (stays usable after) | Modifying elements in place (like `*num += 1` in `iterator_test1.rs`) |
| `v.into_iter()` | `T` | **Consumes** `v` (`v` is moved) | Transforming/moving items out |

`for x in &v` calls `v.iter()`, `for x in &mut v` calls `v.iter_mut()`, and `for x in v` calls `v.into_iter()`.

### Lazy Adapters vs Eager Consumers

Iterators are **lazy**—chained adapters do zero work until a consumer drives `.next()`:

```rust
fn main() {
    let nums = vec![1, 2, 3, 4, 5, 6];

    let doubled_evens: Vec<i32> = nums
        .iter()                 // yields &i32
        .filter(|&&n| n % 2 == 0) // adapter (lazy, takes FnMut predicate)
        .map(|&n| n * 2)        // adapter (lazy, takes FnMut mapper)
        .collect();             // consumer (actually runs the loop!)

    println!("{:?}", doubled_evens); // [4, 8, 12]
    println!("Original intact: {:?}", nums);
}
```

---

## 8. Lifetimes (Including Lifetimes + Closures)

A lifetime (`'a`) is the **scope during which a reference is guaranteed valid**. It never changes how long data lives; it only lets the compiler *verify* that no reference outlives the data it points to.

### Struct Lifetimes (`'a`) vs Method Borrow Lifetimes (`'b`)

From `src/bin/lifetimes_1.rs` and `src/bin/lifetimes_2.rs`:

```rust
struct Broker<'a> {
    building_address: &'a str, // `'a` = lifetime of the underlying data (`s`)
}

impl<'a> Broker<'a> {
    // `'b` is tied to `&self` (how long you borrow the Broker struct itself)
    fn get_temporary_access<'b>(&'b self) -> &'b str {
        self.building_address
    }

    // `'a` is tied to the underlying data, NOT to `self`!
    fn get_permanent_address(&self) -> &'a str {
        self.building_address
    }
}
```

If `broker` is dropped at the end of an inner `{ ... }` block while `building_data` is still alive:
- A reference from `get_permanent_address()` (`&'a str`) **survives**, because it only depends on `building_data`.
- A reference from `get_temporary_access()` (`&'b str`) **cannot** survive past the inner block, because `'b` is tied to `broker` (`&self`).

This works inside `get_temporary_access` because `'a: 'b` (*"`'a` outlives `'b`"*): a longer-lived reference can safely be shortened to a shorter lifetime.

### The 3 Lifetime Elision Rules (Why You Rarely Write `'a`)

Rust automatically fills in lifetimes on functions/methods using three rules:
1. Every reference parameter gets its own distinct lifetime: `fn foo(x: &str, y: &str)` -> `fn foo<'a, 'b>(x: &'a str, y: &'b str)`.
2. If there is **one** input lifetime, all output references get that lifetime: `fn first(x: &str) -> &str` -> `fn first<'a>(x: &'a str) -> &'a str`.
3. If one parameter is `&self` or `&mut self`, all output references get `self`'s lifetime (that's why `fn get(&self) -> &str` in `lifetimes_1.rs` expanded to `fn get<'b>(&'b self) -> &'b str`).

### `'static` Lifetime

`'static` means *"can stay valid for the entire remaining duration of the program."*
- String literals `"hello"` have type `&'static str` (baked into the binary).
- Owned types with **no** short-lived borrows inside them (like `i32`, `String`, `Vec<i32>`) satisfy the bound `T: 'static`! That's why `T: 'static` in `src/utils/array.rs` and `std::thread::spawn` means *"this value owns all its data (or only holds `'static` refs), so it can safely live as long as needed."*

### Advanced Lifetimes with Closures (from `src/bin/lifetime_closures_advanced.rs`)

1. **Capturing a reference with lifetime `'a` (`+ 'a`)**:
   Rust assumes `Box<dyn Fn(...)>` is `+ 'static` by default. If the closure captures a borrowed `&'a str`, you must write `+ 'a`:
   ```rust
   fn create_prefix_checker<'a>(prefix: &'a str) -> impl Fn(&str) -> bool + 'a {
       move |input| input.starts_with(prefix)
   }

   fn get_boxed_logger<'a>(tag: &'a str) -> Box<dyn Fn(&str) + 'a> {
       Box::new(move |msg| println!("[{}] {}", tag, msg))
   }
   ```
2. **Higher-Rank Trait Bounds (`for<'a>`)**:
   When a closure does *not* capture a fixed `'a`, but instead works for **any** lifetime the caller hands it *at the moment the closure is called*:
   ```rust
   fn get_longer_picker() -> impl for<'a> Fn(&'a str, &'a str) -> &'a str {
       |s1, s2| if s1.len() > s2.len() { s1 } else { s2 }
   }
   ```
   Read `for<'a>` as: *"For every possible lifetime `'a`, given two `&'a str`s, this returns an `&'a str`."* (Rust actually infers `for<'a>` automatically for `Fn(&str, &str) -> &str` in many simple cases, and `for<'a>` makes that explicit.)

---

## 9. Concurrency vs Async (`std::thread` vs `async` / `.await` / `tokio`)

Your `src/bin/server.rs` uses **OS threads**, and your `Cargo.toml` already includes **`tokio = { version = "1.0", features = ["full"] }`**. Understanding both—and how `async` connects directly to `traits`, `impl Trait`, and `closures`—ties everything together.

### OS Threads (`std::thread::spawn`) vs Async Tasks (`tokio::spawn`)

| Feature | OS Threads (`std::thread`) | Async Tasks (`async` / `tokio`) |
| :--- | :--- | :--- |
| **Best for** | Heavy CPU work, simple blocking I/O (`src/bin/server.rs`) | High-concurrency I/O (thousands of sockets, HTTP/DB calls, timers) |
| **Scheduling** | OS kernel preemptive scheduler | Cooperative runtime (`tokio`) polling `Future`s |
| **Memory per unit** | ~2 MB stack per OS thread | A few hundred bytes per task state machine |
| **Blocking calls** | `std::thread::sleep`, `std::net::TcpStream` | `tokio::time::sleep`, `tokio::net::TcpStream` (never block the OS thread!) |

### How `async` and `.await` Actually Work

`async fn` is **not** magic—it is syntax sugar built on top of traits and `impl Trait`!

```rust
// When you write:
async fn fetch_number() -> i32 {
    42
}

// The compiler turns it into roughly:
fn fetch_number() -> impl std::future::Future<Output = i32> {
    async { 42 }
}
```

Under the hood, the `Future` trait looks like this:

```rust
pub trait Future {
    type Output;
    fn poll(self: std::pin::Pin<&mut Self>, cx: &mut std::task::Context<'_>) -> std::task::Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

**Three crucial facts about `Future`s in Rust:**
1. **Futures are lazy (unlike JavaScript Promises!).**
   Calling `let f = fetch_number();` does **nothing**—no code runs until you `.await` it or pass it to `tokio::spawn(f)`.
2. **Each `async` block compiles to a state machine struct.**
   Every `.await` point is a place where the function can pause (`Poll::Pending`), hand control back to the Tokio runtime so other tasks can run, and resume later when the OS/waker signals data is ready.
3. **`async move` works just like `move` closures.**
   Use `async move { ... }` when spawning a task (`tokio::spawn`) so the future owns the values it uses instead of borrowing local stack variables that will disappear.

### Complete Working Async Example (Tokio)

Compare this directly with your blocking `src/bin/server.rs` (`std::thread::spawn` + `std::net::TcpListener`). You can drop this into `src/bin/async_demo.rs` and run `cargo run --bin async_demo`:

```rust
use std::time::Duration;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;

async fn fetch_item(name: &str, delay_ms: u64) -> String {
    // Non-blocking sleep: yields control to Tokio so other tasks run meanwhile
    tokio::time::sleep(Duration::from_millis(delay_ms)).await;
    format!("done: {}", name)
}

#[tokio::main] // Sets up the Tokio async runtime and runs this async main to completion
async fn main() -> std::io::Result<()> {
    // 1. Sequential .await (takes ~300ms total)
    let a = fetch_item("first", 150).await;
    let b = fetch_item("second", 150).await;
    println!("Sequential: {}, {}", a, b);

    // 2. Concurrent on the same task with `tokio::join!` (takes ~150ms total!)
    let (c, d) = tokio::join!(
        fetch_item("task-A", 150),
        fetch_item("task-B", 150),
    );
    println!("Concurrent join!: {}, {}", c, d);

    // 3. Background tasks with `tokio::spawn` (requires Send + 'static -> use `async move`)
    let label = String::from("worker-1");
    let handle = tokio::spawn(async move {
        fetch_item(&label, 100).await
    });
    let result = handle.await.unwrap();
    println!("Spawned result: {}", result);

    // 4. Async TCP Echo Server (non-blocking version of src/bin/server.rs)
    let listener = TcpListener::bind("127.0.0.1:4000").await?;
    println!("Async server listening on 127.0.0.1:4000");

    loop {
        let (mut socket, addr) = listener.accept().await?;
        tokio::spawn(async move {
            let mut buf = [0u8; 1024];
            loop {
                match socket.read(&mut buf).await {
                    Ok(0) => break, // connection closed
                    Ok(n) => {
                        if socket.write_all(&buf[..n]).await.is_err() {
                            break;
                        }
                    }
                    Err(e) => {
                        eprintln!("error from {}: {}", addr, e);
                        break;
                    }
                }
            }
        });
    }
}
```

### Common Async Pitfalls to Avoid

1. **Blocking inside async**: Never call `std::thread::sleep` or `std::fs::read` inside a Tokio task—it freezes the entire worker thread for all other tasks! Use `tokio::time::sleep`, `tokio::fs`, or `tokio::task::spawn_blocking(|| ...)` for blocking/CPU work.
2. **Holding non-`Send` data across `.await`**: Since `tokio::spawn` may move a task between worker threads at any `.await` point, everything held across an `.await` must implement `Send` (e.g., use `tokio::sync::Mutex` instead of holding a `std::sync::MutexGuard` across `.await`).
3. **Async in traits**: Since Rust 1.75 (and in Edition 2024), you can write `async fn` directly inside traits for static dispatch:
   ```rust
   trait DataStore {
       async fn load(&self, key: &str) -> String;
   }
   ```
   (Note: `async fn` in traits is not directly `dyn DataStore`-compatible yet without boxing the future into `Pin<Box<dyn Future<Output = String> + Send + '_>>`.)

---

## 10. Quick Decision Cheat Sheet

| Question | Choice |
| :--- | :--- |
| Need to read / mutate / consume a value? | `&T` (read) / `&mut T` (mutate) / `T` (take ownership) |
| Need a function to accept *any* type implementing a trait? | `<T: Trait>` or `impl Trait` (fast, static dispatch) |
| Need a `Vec` of mixed types or return different types from `if`/`else`? | `Box<dyn Trait>` or `&dyn Trait` (dynamic dispatch via vtable) |
| Accepting a callback in a function? | `FnOnce` (called once) < `FnMut` (mutates/called many times) < `Fn` (read-only/shared) |
| Returning a single closure from a function? | `-> impl Fn(...)` (+ `move` if capturing local values) |
| Returning different closures or storing in a struct without generics? | `-> Box<dyn Fn(...)>` (add `+ 'a` if it captures `&'a`) |
| Taking a function pointer with NO captures? | `fn(Args) -> Ret` |
| Need CPU parallelism or simple blocking code? | `std::thread::spawn` |
| Need high-concurrency network/I/O? | `async fn`, `.await`, `tokio::spawn`, `tokio::join!` |
