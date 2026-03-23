# Rust Beginner

# Rust for Beginners 2025

> **How to use this document:** All solutions are collected at the very end. Try to solve each challenge on your own before scrolling down.

## Day 1 – Introduction to Rust

### What is Rust and what are its advantages?

Rust is a modern systems programming language focused on **safety**, **speed**, and **concurrency**. It was developed by Mozilla Research and first released publicly in 2010. Rust is designed as a modern successor to C and C++: comparable performance and control over system resources, but with a significantly stronger focus on safety and robustness.

#### Memory Safety

One of Rust's primary goals is to eliminate memory safety bugs. This is achieved through the **ownership model**: every region of memory has exactly one owner responsible for freeing it. This prevents bugs like _dangling pointers_ or _race conditions_ that can occur in C without careful programming.

#### Concurrency Without Data Races

Rust enables parallel execution without worrying about access conflicts. The ownership and type system ensure at **compile time** that unsafe states are prevented.

#### Performance

Rust delivers performance comparable to C and C++. There is no garbage collection and minimal runtime overhead. Rust programs run directly on the hardware.

#### Modern Tooling

**Cargo** is Rust's excellent build system and package manager. The community provides a large number of _crates_(packages) via [crates.io](https://crates.io/).

#### Active Community

Rust has been voted the "most loved programming language" by developers for several years running (Stack Overflow Developer Survey).

### Installing Rust

Follow the official installation guide: https://www.rust-lang.org/tools/install

We recommend **VS Code** (https://code.visualstudio.com/) as your IDE, with these extensions:

- `rust-analyzer`
- `CodeLLDB` (macOS and Linux)
- `Microsoft C/C++ Extension` (Windows)

### Your First Program

Create a new project:

```bash
cargo new hello_world
cd hello_world
```

This creates the following structure:

|     |     |
| --- | --- |
| File | Description |
| `Cargo.toml` | Project configuration file |
| `.gitignore` | Files and folders ignored by Git |
| `src/main.rs` | Entry point of the program |

**Cargo.toml:**

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2021"

[dependencies]
```

|     |     |
| --- | --- |
| Field | Description |
| `name` | Name of the project |
| `version` | Version of the project |
| `edition` | Rust edition (2021 is currently recommended) |

#### Building and Running

```bash
# Debug build (fast to compile, includes debug info)
cargo build
./target/debug/hello_world

# Build and run directly
cargo run

# Release build (optimised, for production)
cargo build --release
./target/release/hello_world
```

> **Tip:** During development `cargo run` is all you need. Use `--release` only when performance matters.

**The Cargo workflow:**

```mermaid
flowchart LR
    A[Write code\nsrc/main.rs] --> B[cargo build]
    B --> C{Build successful?}
    C -- Yes --> D[Binary in target/debug/]
    C -- No --> E[Compiler errors with hints]
    E --> A
    D --> F[cargo run executes binary]
    F --> G[cargo test runs tests]
```

---

## Data Types & Variables

### Primitive Types

|     |     |     |     |
| --- | --- | --- | --- |
| Type | Description | Example | Size |
| `i32` | 32-bit signed integer | `let x: i32 = -5;` | 4 bytes |
| `u32` | 32-bit unsigned integer | `let x: u32 = 5;` | 4 bytes |
| `usize` | Architecture-dependent integer | `let x: usize = 5;` | 4 or 8 bytes |
| `f32` | 32-bit floating point | `let x: f32 = 5.0;` | 4 bytes |
| `f64` | 64-bit floating point (default) | `let x: f64 = 5.0;` | 8 bytes |
| `bool` | Boolean | `let x: bool = true;` | 1 byte |
| `char` | Unicode character | `let x: char = 'a';` | 4 bytes |

### Mutability – `mut`

Variables in Rust are **immutable by default**. This is a deliberate design principle: it prevents unintentional changes.

```rust
fn main() {
    let x = 5;
    // x = 6; // Error: x is immutable

    let mut y = 5;
    y = 6; // OK
    println!("y = {y}");
}
```

### Constants

Constants are values that **never** change. They must always be type-annotated and are evaluated at compile time.

```rust
const PI: f64 = 3.14159265;
const MAX_SCORE: u32 = 100;

fn main() {
    println!("PI = {PI}, MAX_SCORE = {MAX_SCORE}");
}
```

### Shadowing and Scope

Shadowing allows you to re-declare a variable with the same name. Unlike `mut`, you can even change the type.

```rust
fn main() {
    let x = 5;
    let x = x + 1; // shadowing: new x

    {
        let x = x * 2; // shadowing in inner scope
        println!("x in inner scope: {x}"); // 12
    }

    println!("x in outer scope: {x}"); // 6
}
```

> **Scope:** The scope is defined by curly braces `{}`. Variables declared inside a scope are only valid within that scope.

### Comments

```rust
// Single-line comment

/*
   Multi-line
   comment
*/

/// Documentation comment (for functions and structs)
fn my_function() {}
```

## Strings & Memory

### Heap, Stack, and Static

Before working with strings, it helps to know where data lives in memory:

```mermaid
flowchart TB
    subgraph Memory Layout
        direction TB
        S["🟦 STACK ────────────── Fixed-size values Function frames Pointers Fast – LIFO order"]
        H["🟩 HEAP ────────────── Dynamic data String contents Vec contents Slower – allocated at runtime"]
        ST["🟨 STATIC ────────────── String literals (&str) Constants Program lifetime Read-only"]
    end
    S -- "pointer points into" --> H
    S -- "pointer points into" --> ST
```

|     |     |     |
| --- | --- | --- |
| Region | Property | Used for |
| **Stack** | Fixed size, LIFO, very fast | Primitive types, pointers |
| **Heap** | Variable size, dynamic, slower | `String`, `Vec`, complex types |
| **Static** | Known at compile time, lives for the whole program | String literals (`&str`) |

### `String` vs. `&str`

```rust
fn main() {
    // String: mutable, allocated on the heap
    let mut s1 = String::from("Hello");
    s1.push_str(", world!");
    println!("{s1}"); // Hello, world!

    // &str: immutable string slice (a reference)
    let s2 = "Hello"; // lives in static memory
    println!("{s2}");

    // &str → String
    let mut s3 = s2.to_string();
    s3.push_str(", Rust!");
    println!("{s3}"); // Hello, Rust!

    // String → &str
    let s4: &str = &s3;
    println!("{s4}");
}
```

**Rule of thumb:**

- Need a mutable string? → `String`
- Only need to read? → `&str`

### String Slices

```rust
fn main() {
    let s = String::from("Hello, world!");

    let hello = &s[0..5];  // or &s[..5]
    let world = &s[7..12]; // or &s[7..]

    println!("{hello}"); // Hello
    println!("{world}"); // world!
}
```

> **Watch out with non-ASCII characters!** Bytes and characters are not the same thing:

```rust
fn main() {
    let emoji = String::from("🦀🔥");

    // WRONG: panic if byte index falls in the middle of a character
    // let c = &emoji[0..1];

    // CORRECT: iterate using chars()
    let first = emoji.chars().nth(0);
    println!("{:?}", first); // Some('🦀')
}
```

### Standard Library – `std::io`

```rust
use std::io;

fn read_favorite_food() -> io::Result<()> {
    let stdin = io::stdin();
    let mut input = String::new();

    println!("What is your favourite food?");
    stdin.read_line(&mut input)?;

    // trim() removes leading/trailing whitespace and newlines
    let input = input.trim();

    println!("Your favourite food is: {input}");
    Ok(())
}
```

**Key** `std` **modules:**

|     |     |
| --- | --- |
| Module | Contents |
| `std::io` | Input and output |
| `std::collections` | HashMap, BinaryHeap, etc. |
| `std::fs` | File system |
| `std::thread` | Threads |

## Challenge – Strings & User Input

> **Learning goals:** `read_line`, string manipulation, first custom output

### Challenge: Pirate Name Generator

```
Ask the user for the colour of their favourite animal
and a body part, then print the pirate name: "Cap'n GreenFoot"
```

**Starter code:**

```rust
use std::io;

fn main() {
    let stdin = io::stdin();
    let mut color = String::new();
    let mut body_part = String::new();

    println!("Ahoy! How shall we call ye?");
    // Read color ...
    // Read body part ...
    // Build and print the pirate name ...
}
```

## Error Handling – Option, Result, match

### `Option<T>`

`Option` represents a value that may or may not be present.

```mermaid
flowchart LR
    A[Value exists?] -- Yes --> B["Some(value)"]
    A -- No --> C["None"]
    B --> D[Use with match or unwrap]
    C --> D
```

```rust
fn main() {
    let present: Option<i32> = Some(42);
    let missing: Option<i32> = None;

    match present {
        Some(value) => println!("Value: {value}"),
        None        => println!("No value"),
    }
}
```

### `Result<T, E>`

`Result` represents either success (`Ok`) or failure (`Err`).

```mermaid
flowchart LR
    A[Operation] -- Succeeds --> B["Ok(value)"]
    A -- Fails --> C["Err(error)"]
    B --> D[Process result with match or ?]
    C --> D
```

```rust
use std::fs::File;

fn main() {
    let file = File::open("hello.txt");

    match file {
        Ok(f)  => println!("File opened: {:?}", f),
        Err(e) => println!("Error: {e}"),
    }
}
```

### `match`

`match` compares a value against patterns and executes the matching branch.

```rust
fn main() {
    let x = 5;

    match x {
        1 => println!("one"),
        2 => println!("two"),
        3 | 4 => println!("three or four"),
        5..=9 => println!("five to nine"),
        _ => println!("something else"),
    }

    // match as an expression (returns a value)
    let label = match x {
        1 => "one",
        _ => "more than one",
    };
    println!("{label}");
}
```

### `unwrap` and `expect`

Shorthand for the `Some`/`Ok` case. **Panics** on `None`/`Err`:

```rust
fn main() {
    let x: Option<i32> = Some(5);
    let value = x.unwrap(); // returns 5, or panics on None

    let y: Option<i32> = None;
    // y.unwrap();                          // panic!
    // y.expect("Error: no value present"); // panic with message
}
```

> **When to use** `unwrap`**/**`expect`**?** Only when you are **certain** the value is present. Like in example code or tests. In production code prefer `match` or the `?` operator.

### The `?` Operator

Shorthand for propagating errors. Can only be used in functions that return `Option` or `Result`.

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_file() -> io::Result<String> {
    let mut file = File::open("hello.txt")?; // error is forwarded
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}
```

---

## Challenge – Error Handling & String Parsing

> **Learning goals:** `parse()`, `char::to_digit()`, unpacking `Result`

### Challenge: Digit Sum

```
Ask the user for a two-digit number and print the digit sum.
Example: 47 → 4 + 7 = 11

Useful methods:
- str::parse()      to convert a string to a number
- char::to_digit(10) to convert a single character to a digit
```

---

## Functions

### Basic Structure

```rust
fn main() {
    let result = add(3, 4);
    println!("3 + 4 = {result}");
}

fn add(x: i32, y: i32) -> i32 {
    x + y // no semicolon = return value
}
```

> **Statements vs. Expressions:**
> 
> - **Statement**: performs an action, returns no value (e.g. `let x = 5;`)
> - **Expression**: evaluates to a value (e.g. `x + y`, `{ let a = 1; a + 2 }`)

### Return Values

```rust
// With explicit return (for early exit)
fn divide(x: i32, y: i32) -> Option<i32> {
    if y == 0 {
        return None;
    }
    Some(x / y)
}

// Last expression as implicit return value
fn square(x: i32) -> i32 {
    x * x
}
```

### User Input Helper

This helper function is useful for many challenges:

```rust
use std::io::{self, Write};

fn read_input(prompt: &str) -> String {
    print!("{prompt}");
    io::stdout().flush().unwrap();
    let mut input = String::new();
    io::stdin().read_line(&mut input).unwrap();
    input.trim().to_string()
}
```

---

## Challenge – Functions & Tests

> **Learning goals:** Writing your own functions, `if` logic, first unit tests

### Challenge: Leap Year Checker

```
Write a function is_leap_year(year: u32) -> bool
that checks whether a year is a leap year.

Gregorian leap year rules:
1. Divisible by 4   → leap year (with exceptions below)
2. Divisible by 100 → NOT a leap year (with exception below)
3. Divisible by 400 → IS a leap year

Write tests for your function too!
```

**Starter code:**

```rust
fn main() {
    // Read user input and call is_leap_year
}

fn is_leap_year(year: u32) -> bool {
    todo!() // implement the logic here
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_leap_year() {
        assert_eq!(is_leap_year(2000), true);
        assert_eq!(is_leap_year(2024), true);
        assert_eq!(is_leap_year(1900), false);
        assert_eq!(is_leap_year(2025), false);
    }
}
```

## Control Flow

### `if` Expressions

```rust
fn main() {
    let number = 7;

    if number < 5 {
        println!("less than 5");
    } else if number == 5 {
        println!("exactly 5");
    } else {
        println!("greater than 5");
    }

    // if as an expression
    let label = if number % 2 == 0 { "even" } else { "odd" };
    println!("{number} is {label}");
}
```

**Comparison operators:**

|     |     |
| --- | --- |
| Operator | Meaning |
| `<` | Less than |
| `>` | Greater than |
| `==` | Equal |
| `!=` | Not equal |
| `<=` | Less than or equal |
| `>=` | Greater than or equal |
| `&&` | AND |
| `\|` | OR  |
| `!` | NOT |

### `loop`

```rust
fn main() {
    let mut counter = 0;

    let result = loop {
        counter += 1;
        if counter == 10 {
            break counter * 2; // return value from loop
        }
    };

    println!("Result: {result}"); // 20
}
```

Loop labels for nested loops:

```rust
fn main() {
    'outer: loop {
        loop {
            break 'outer; // breaks the outer loop
        }
    }
    println!("Outer loop exited");
}
```

### `while`

```rust
fn main() {
    let mut number = 3;
    while number != 0 {
        println!("{number}!");
        number -= 1;
    }
    println!("Liftoff!");
}
```

### `for`

```rust
fn main() {
    let numbers = [10, 20, 30, 40, 50];

    for element in numbers {
        println!("{element}");
    }

    // Range
    for i in 1..=5 {
        println!("{i}");
    }

    // Reverse
    for i in (1..=3).rev() {
        println!("{i}!");
    }
}
```

**When to use which loop:**

```mermaid
flowchart TD
    A[Which loop?] --> B{Number of iterations known?}
    B -- Yes, fixed collection --> C[for loop for x in collection]
    B -- Yes, range --> D[for loop for i in 1..=n]
    B -- No, condition-based --> E{Can condition be checked upfront?}
    E -- Yes --> F[while loop while condition]
    E -- No / infinite --> G[loop with break]
```

---

## Challenges – Control Flow

> **Learning goals:** `for`, `if/else`, loops, arithmetic, formatted output

### Challenge: FizzBuzz

```
Write an app that plays the word game Fizz Buzz up to 100:
- Divisible by 3 → print "Fizz"
- Divisible by 5 → print "Buzz"
- Divisible by both 3 and 5 → print "Fizz Buzz"
- Otherwise: print the number itself

At the end, print how many Fizz, Buzz, and Fizz Buzz were found.
```

### Challenge: Tip Calculator

```
Write a program that splits a restaurant bill evenly among guests.
Calculate the tip and print:
- Total amount per guest
- Bill share (without tip) per guest
- Tip per guest
- Total tip amount

Tip: use {:.2} for two decimal places: println!("Amount: {:.2}", amount);
```

## Slices & Vectors

### Arrays (Fixed Length)

```rust
fn main() {
    let mut list = [1, 2, 3, 4, 5];
    list[0] = 10;
    println!("{:?}", list); // [10, 2, 3, 4, 5]
    println!("Length: {}", list.len());
}
```

### Vectors (Dynamic Length)

```rust
fn main() {
    // Empty vector
    let mut vector: Vec<i32> = Vec::new();
    vector.push(1);
    vector.push(2);
    vector.push(3);

    // With macro
    let mut v = vec![10, 20, 30];

    // Access
    println!("{}", v[0]);       // 10, panics if out of bounds
    println!("{:?}", v.get(0)); // Some(10), safe

    // Removing elements
    v.pop();      // removes the last element
    v.remove(0);  // removes element at index 0

    println!("{:?}", v);
}
```

### Slices

A slice is a reference to a portion of an array or vector:

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    let middle = &v[1..4]; // [2, 3, 4]
    println!("{:?}", middle);
}
```

## Challenge – Slices & Vectors

> **Learning goals:** `Vec`, `loop`, collecting user input into a list, computing an average

### Challenge: Step Counter

```
Write an app where the user can enter their step count for each of the last n days.
The app calculates the arithmetic mean.
- Confirm each entry with Enter; an empty line ends the input.
- Print the result rounded to the nearest whole number (no decimal places).
```

## Ownership & Borrowing

### What is Ownership?

Ownership is Rust's most distinctive feature. It enables memory safety **without a garbage collector**.

**The three rules:**

1.  Every value in Rust has exactly **one** variable as its owner.
2.  There can only ever be **one** owner at a time.
3.  When the owner goes out of scope, the value is **dropped**.

### Move Semantics

```mermaid
flowchart LR
    subgraph "let s2 = s1"
        A["s1 (String on heap)"] -- "ownership MOVED" --> B["s2 (same heap data)"]
        A -- "s1 is now invalid ❌" --> X[ ]
    end
    subgraph "let s2 = s1.clone()"
        C["s1 (heap data)"] -- "deep copy" --> D["s2 (new heap data)"]
        C -- "s1 still valid ✓" --> C
    end
```

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1; // s1 is MOVED into s2 — s1 is no longer valid

    // println!("{s1}"); // Error: s1 has been moved
    println!("{s2}"); // OK

    // Deep copy with clone()
    let s3 = s2.clone();
    println!("{s2}"); // still valid
    println!("{s3}"); // also valid
}
```

> **Note:** Primitive types (`i32`, `bool`, `char`, etc.) are automatically copied because they live on the stack and implement the `Copy` trait.

### Borrowing

Borrowing lets you access data **without taking ownership**:

```rust
fn main() {
    let s = String::from("hello");

    let length = calculate_length(&s); // s is borrowed, not moved

    println!("'{s}' has {length} characters."); // s is still valid
}

fn calculate_length(s: &String) -> usize {
    s.len()
} // borrow ends here
```

### Mutable References

```rust
fn main() {
    let mut s = String::from("hello");
    append(&mut s);
    println!("{s}"); // hello, world!
}

fn append(s: &mut String) {
    s.push_str(", world!");
}
```

**Borrowing rules:**

```mermaid
flowchart TD
    A[Borrowing a value] --> B{Mutable borrow?}
    B -- Yes --> C{Any other borrows exist?}
    C -- Yes --> D["❌ Compile error Only ONE &mut at a time No mixing &mut and &"]
    C -- No --> E["✅ One &mut reference allowed"]
    B -- No --> F["✅ Any number of & references allowed"]
```

- At any given time: either **one mutable** reference **or** any number of **immutable** references.
- References must always be **valid** (no dangling references).

## Challenge – Ownership & Borrowing

**Learning goal:** Understand and fix ownership errors

Find and fix all ownership, mutability, and borrowing bugs in this program (there are 7):

```rust
fn add_order(orders: mut Vec<i32>, id: i32) {
    &orders.push(id);
}

fn remove_order(orders: &mut Vec<i32>, id: i32) {
    let mut index_to_remove = None;
    for (index, order_id) in orders.iter().enumerate() {
        if order_id == id {
            index_to_remove = Some(index);
            break;
        }
    }
    if let Some(index) = index_to_remove {
        orders.remove(index);
    }
}

fn list_orders(orders: Vec<i32>) {
    for order in orders {
        println!("Order ID: {order}");
    }
}

fn main() {
    let mut orders = Vec::new();
    add_order(orders, 1);
    add_order(orders, 2);

    println!("Current orders:");
    list_orders(orders);

    remove_order(orders, 1);

    println!("Orders after removal:");
    list_orders(&orders);
}
```

> **Hint:** Look for issues with `&mut` vs `mut`, dereferencing with `*`, and when `&` is needed at call sites.

## Enums

Enums are types that can have several different variants.

```rust
enum Color {
    Red,
    Green,
    Blue,
    Custom(u8, u8, u8), // with associated data
}

enum WebEvent {
    PageLoaded,
    KeyPressed(char),
    FormSubmitted(String),
}

fn handle_event(event: WebEvent) {
    match event {
        WebEvent::PageLoaded           => println!("Page loaded"),
        WebEvent::KeyPressed(c)        => println!("Key '{c}' pressed"),
        WebEvent::FormSubmitted(data)  => println!("Form: {data}"),
    }
}
```

### Custom Error Types

```rust
use std::fmt;

#[derive(Debug)]
enum MyError {
    IoError(std::io::Error),
    ParseError(String),
}

impl fmt::Display for MyError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            MyError::IoError(e)    => write!(f, "IO error: {e}"),
            MyError::ParseError(s) => write!(f, "Parse error: {s}"),
        }
    }
}
```

## Structs & Traits

### Structs

A struct groups several related values together. Comparable to a record or class in other languages.

```rust
struct User {
    pub username: String,
    pub email: String,
    login_count: u64,
    active: bool,
}

impl User {
    // Constructor (convention)
    fn new(email: String, username: String) -> Self {
        User {
            email,
            username,
            login_count: 0,
            active: true,
        }
    }

    fn whoami(&self) -> String {
        format!("Username: {}", self.username)
    }

    fn is_active(&self) -> bool {
        self.active
    }
}

fn main() {
    let user = User::new(
        "alice@example.com".to_string(),
        "alice".to_string(),
    );
    println!("{}", user.whoami());
}
```

### Traits

A trait defines shared behaviour. Comparable to an interface in other languages.

```mermaid
classDiagram
    class Summary {
        <<trait>>
        +summarize() String
    }
    class Article {
        +title: String
        +author: String
        +summarize() String
    }
    class Tweet {
        +username: String
        +content: String
        +summarize() String
    }
    Summary <|.. Article : implements
    Summary <|.. Tweet : implements
```

```rust
trait Summary {
    fn summarize(&self) -> String;
}

struct Article {
    title: String,
    author: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{}, by {}", self.title, self.author)
    }
}

struct Tweet {
    username: String,
    content: String,
}

impl Summary for Tweet {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}

// Traits as parameters
fn print_summary(item: &impl Summary) {
    println!("{}", item.summarize());
}
```

## Challenge – Structs & Traits

**Learning goal:** Combine structs, traits, and vectors

### Ron's Spellbook

```
Build an app for Ron's spellbook with these features:
- Display an existing spell
- List all spell names
- Add a new spell
- Remove a spell
- After each action, ask again what to do until the user types "exit"

Create:
- struct Spell      { name: String, description: String }
- struct Spellbook  { spells: Vec<Spell> }
- Spellbook::new()  with 5 starter spells:
    "Expelliarmus"     / "Disarming Charm"
    "Lumos"            / "Illumination Charm"
    "Wingardium Leviosa" / "Levitation Charm"
    "Accio"            / "Summoning Charm"
    "Nox"              / "Extinguishing Charm"
- trait Write: add_spell, remove_spell
- trait Read:  list_spells, find_spell
```

## Modules & Crates

### Modules in One File

```rust
// In main.rs or lib.rs
mod math {
    pub fn add(a: i32, b: i32) -> i32 {
        a + b
    }

    pub fn subtract(a: i32, b: i32) -> i32 {
        a - b
    }
}

fn main() {
    let sum = math::add(5, 3);
    println!("5 + 3 = {sum}");
}
```

> `pub`**:** Makes an item public without `pub` it is only accessible inside the module.

### Modules Across Multiple Files

```mermaid
flowchart TD
    main["main.rs mod math;"] --> math["math.rs pub fn add(…)"]
    main --> player["player.rs pub struct Player"]
    main --> game["game.rs pub struct Game"]
    game -- "use crate::player::Player" --> player
```

```
src/
  main.rs
  math.rs
```

```rust
// math.rs
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

```rust
// main.rs
mod math;

fn main() {
    println!("{}", math::add(5, 3));
}
```

### Creating a Library Crate

```bash
cargo new my_library --lib
```

```toml
# In the Cargo.toml of the project that uses the library:
[dependencies]
my_library = { path = "../my_library" }
```

```rust
// Usage
use my_library::add;

fn main() {
    println!("{}", add(10, 20));
}
```

## Challenge – Modules & Crates

**Learning goal:** Structure code into library crates

```
Create a Rust library crate called `arithmetic_ops` that provides
these functions for u64 values:
- add(a, b)      -> u64
- subtract(a, b) -> u64
- multiply(a, b) -> u64
- divide(a, b)   -> Option<u64>  (None when dividing by 0)

Then use this crate in a separate binary project.
```

## Testing

### Test Functions

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_works() {
        assert_eq!(2 + 2, 4);
    }

    #[test]
    fn this_test_fails() {
        assert!(1 == 2, "1 is not equal to 2");
    }

    #[test]
    #[should_panic]
    fn expects_panic() {
        panic!("This is intentional");
    }
}
```

Run tests:

```bash
cargo test                   # all tests
cargo test test_add          # only tests whose name contains "test_add"
cargo test -- --nocapture    # show println! output
```

### Assert Macros

|     |     |
| --- | --- |
| Macro | Description |
| `assert!(expression)` | Passes when expression is `true` |
| `assert_eq!(left, right)` | Passes when both values are equal |
| `assert_ne!(left, right)` | Passes when both values are not equal |

### Complete Example

```rust
pub fn add(a: i32, b: i32) -> i32 { a + b }
pub fn subtract(a: i32, b: i32) -> i32 { a - b }
pub fn divide(a: i32, b: i32) -> Result<i32, &'static str> {
    if b == 0 {
        Err("Division by zero is not allowed.")
    } else {
        Ok(a / b)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        assert_eq!(add(1, 2), 3);
        assert_eq!(add(-1, 1), 0);
    }

    #[test]
    fn test_divide_ok() {
        assert_eq!(divide(10, 2), Ok(5));
    }

    #[test]
    fn test_divide_by_zero() {
        assert!(divide(10, 0).is_err());
    }
}
```

### `PartialEq` for Custom Types

To use `assert_eq!` with your own structs:

```rust
#[derive(Debug, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

#[test]
fn test_point() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = Point { x: 1, y: 2 };
    assert_eq!(p1, p2);
}
```

## Iterators & Closures

### Closures

Closures are anonymous functions that can capture variables from their surrounding environment.

```rust
fn main() {
    // Closure stored in a variable
    let add_one = |x: i32| x + 1;
    println!("{}", add_one(5)); // 6

    // Multi-line closure
    let greet = |name: &str| {
        let greeting = format!("Hello, {name}!");
        println!("{greeting}");
    };
    greet("Alice");
}
```

### Iterators

An iterator produces elements of a sequence one at a time.

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];

    // Manual
    let mut iter = numbers.iter();
    println!("{:?}", iter.next()); // Some(1)
    println!("{:?}", iter.next()); // Some(2)

    // In a for loop
    for number in &numbers {
        println!("{number}");
    }
}
```

### Iterator Methods

```mermaid
flowchart LR
    V["vec![1,2,3,4,5]"] --> IT[".iter()"]
    IT --> F[".filter(|x| x % 2 == 0)"]
    F --> M[".map(|x| x * x)"]
    M --> C[".collect()"]
    C --> R["vec![4, 16]"]
```

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];

    // .map() – transform each element
    let squares: Vec<i32> = numbers.iter().map(|&x| x * x).collect();
    println!("{:?}", squares); // [1, 4, 9, 16, 25]

    // .filter() – keep only matching elements
    let evens: Vec<_> = numbers.iter().filter(|&&x| x % 2 == 0).collect();
    println!("{:?}", evens); // [2, 4]

    // .enumerate() – attach an index to each element
    for (index, value) in numbers.iter().enumerate() {
        println!("{index}: {value}");
    }

    // Chaining
    let sum_of_even_squares: i32 = numbers
        .iter()
        .filter(|&&x| x % 2 == 0)
        .map(|&x| x * x)
        .sum();
    println!("Sum of even squares: {sum_of_even_squares}"); // 20
}
```

**Key iterator methods:**

|     |     |
| --- | --- |
| Method | Description |
| `.map(f)` | Transforms each element |
| `.filter(p)` | Keeps only elements where `p` is true |
| `.enumerate()` | Attaches an index to each element |
| `.collect()` | Converts the iterator into a collection |
| `.sum()` | Sums all elements |
| `.count()` | Counts elements |
| `.any(p)` | True if at least one element satisfies `p` |
| `.all(p)` | True if all elements satisfy `p` |
| `.find(p)` | First element satisfying `p` |

### Complex Example

```rust
#[derive(Debug)]
struct Product {
    name: String,
    price: f64,
    category: String,
}

fn main() {
    let products = vec![
        Product { name: "Laptop".into(),   price: 999.0, category: "Electronics".into() },
        Product { name: "Book".into(),     price: 29.0,  category: "Education".into() },
        Product { name: "Keyboard".into(), price: 79.0,  category: "Electronics".into() },
        Product { name: "Course".into(),   price: 49.0,  category: "Education".into() },
    ];

    // All electronics over $100
    let expensive: Vec<_> = products
        .iter()
        .filter(|p| p.category == "Electronics" && p.price > 100.0)
        .collect();

    println!("Expensive electronics:");
    for p in &expensive {
        println!("  {} – ${:.2}", p.name, p.price);
    }

    // Total value of all products
    let total: f64 = products.iter().map(|p| p.price).sum();
    println!("Total value: ${:.2}", total);
}
```

## Macros

### Declarative Macros with `macro_rules!`

Macros generate code that is evaluated at compile time.

```rust
#[macro_export]
macro_rules! log {
    // variant 1: message only
    ($msg:expr) => {
        println!("[{}] {}", file!(), $msg);
    };
    // variant 2: level + message
    ($level:expr, $msg:expr) => {
        println!("[{}] [{}] {}", file!(), $level, $msg);
    };
}

fn main() {
    log!("Program started");
    log!("INFO", "User logged in");
}
```

**Placeholder types:**

|     |     |     |
| --- | --- | --- |
| Placeholder | Description | Example |
| `$x:expr` | Expression | `1 + 2`, `"hi"` |
| `$x:ident` | Identifier | `foo`, `result` |
| `$x:ty` | Type | `i32`, `Option<String>` |
| `$x:literal` | Literal value | `"hello"`, `42` |
| `$x:block` | Block | `{ let x = 1; x }` |
| `$x:pat` | Pattern | `Some(x)`, `42` |

### Useful Macro: User Input

```rust
#[macro_export]
macro_rules! input {
    ($prompt:expr) => {{
        use std::io::{self, Write};
        print!("{}", $prompt);
        io::stdout().flush().unwrap();
        let mut buf = String::new();
        io::stdin().read_line(&mut buf).expect("Failed to read input");
        buf.trim().to_string()
    }};
}

fn main() {
    let name = input!("Enter your name: ");
    println!("Hello, {name}!");
}
```

### `cargo expand`

Shows how the compiler expands macros:

```bash
cargo install cargo-expand
cargo expand
```

## Lifetimes

Lifetimes are Rust's mechanism for ensuring **references always point to valid data**.

### Why Lifetimes?

```rust
fn main() {
    let r: &i32;
    {
        let x = 5;
        r = &x; // Error: x does not live long enough
    }
    // println!("{r}"); // r would point to freed memory
}
```

Rust catches this at **compile time**: no runtime error, no crash.

### The Problem: Ambiguous Return Reference

```rust
// Does not compile: which reference is returned?
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() { x } else { y }
}
```

The compiler cannot tell whether the returned reference has the lifetime of `x` or `y`.

### Solution: Generic Lifetime Annotations

```mermaid
flowchart LR
    subgraph "fn longest<'a>(x: &'a str, y: &'a str) -> &'a str"
        X["x &'a str"] --> R["return &'a str"]
        Y["y &'a str"] --> R
    end
    note["'a = the shorter of\nthe two input lifetimes"]
```

```rust
// 'a means: the return value lives at least as long as the shorter input
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("long string");
    let result;
    {
        let s2 = String::from("short");
        result = longest(s1.as_str(), s2.as_str());
        println!("Longest: {result}"); // OK, s2 is still valid here
    }
    // println!("{result}"); // Error: s2 no longer valid
}
```

> **Important:** Lifetimes do **not** extend the lifetime of data. They only describe the relationship between references.

### Lifetimes in Structs

If a struct holds a reference, it needs lifetime annotations:

```rust
struct Important<'a> {
    part: &'a str, // this reference must live at least as long as the struct
}

fn main() {
    let novel = String::from("Long book...");
    let first_line = novel.split('.').next().expect("No period found");
    let i = Important { part: first_line };
    println!("Important: {}", i.part);
}
```

### Lifetime Elision

The compiler can infer lifetimes automatically in many cases (_elision_):

```rust
// Rust infers the lifetime automatically:
fn first_word(s: &str) -> &str {         // equivalent to:
    &s[..s.find(' ').unwrap_or(s.len())] // fn first_word<'a>(s: &'a str) -> &'a str
}
```

### Summary Table

|     |     |
| --- | --- |
| Situation | Lifetime annotation needed? |
| Function takes a reference, returns nothing | No  |
| Function returns a reference (one input) | Usually no (elision) |
| Function returns a reference (multiple inputs) | Yes |
| Struct holds a reference | Yes |

---

## Final Project: The Crust of Rust

### Overview

Build a console trivia game about Rust that keeps a Hall of Fame.

**Game flow:**

```mermaid
flowchart TD
    A[Player enters name] --> B[Random statement shown]
    B --> C[Player answers: true or false]
    C --> D{Correct?}
    D -- Yes --> E[+1 point]
    E --> F{All statements answered?}
    F -- No --> B
    F -- Yes --> G["🎉 YOU WIN! Enter name for Hall of Fame"]
    D -- No --> H[Game over Save score to Hall of Fame]
    H --> I[Show Top 3 Hall of Fame]
    G --> I
    I --> J{Play again?}
    J -- Yes --> A
    J -- No --> K[Goodbye!]
```

### Step-by-Step Guide

#### Step 1: Create the project

```bash
cargo new crust_of_rust
cd crust_of_rust
```

Add the `rand` dependency to `Cargo.toml`:

```toml
[dependencies]
rand = "0.8"
```

#### Step 2: File structure

```
src/
  main.rs
  statement.rs
  player.rs
  hall_of_fame.rs
  game.rs
```

#### Step 3: Implement `statement.rs`

Implement `Statement` with:

- Fields `text: String` and `is_true: bool`
- Method `new(text: &str, is_true: bool) -> Self`
- Method `check_answer(&self, answer: &str) -> bool`

#### Step 4: Implement `player.rs`

Implement `Player` with:

- Fields `name: String` and `score: usize`
- Method `new(name: &str) -> Self`
- Method `increment_score(&mut self)`

#### Step 5: Implement `hall_of_fame.rs`

Implement `HallOfFame` with:

- A vector of entries (name + score)
- Method `add_entry(&mut self, name: &str, score: usize)`
- Method `display(&self)` shows Top 3

#### Step 6: Implement `game.rs`

Implement `Game` with:

- Random statement selection (no repeats)
- Game logic (read input, check answer, award points)
- Player creation
- Hall-of-Fame integration

#### Step 7: Write tests

Write at least tests for:

- `Statement::check_answer` (correct and incorrect answers)
- Hall-of-Fame sorting

#### Step 8: Logging macro

Create a macro `log!(LEVEL, "message")` in a separate file `debug_log.rs`.

### Game Scaffold – `main.rs`

```rust
mod game;
mod hall_of_fame;
mod player;
mod statement;

use game::Game;
use statement::Statement;

fn main() {
    let statements = vec![
        Statement::new("Rust is primarily a functional programming language.", false),
        Statement::new("Rust has no garbage collector.", true),
        Statement::new("Rust was originally designed by Graydon Hoare.", true),
        Statement::new("Rust allows null pointers for memory safety.", false),
        Statement::new("Variables in Rust are immutable by default.", true),
        Statement::new("Rust is developed and sponsored by Microsoft.", false),
        Statement::new("Rust uses borrowing and ownership for memory management.", true),
        Statement::new("Rust does not support asynchronous programming.", false),
        Statement::new("The Rust compiler is called 'rustc'.", true),
        Statement::new("Cargo is Rust's build system and package manager.", true),
    ];

    let mut game = Game::new(statements);

    loop {
        game.start();

        let input = {
            use std::io::{self, Write};
            print!("\nPlay again? (yes/no): ");
            io::stdout().flush().unwrap();
            let mut e = String::new();
            io::stdin().read_line(&mut e).unwrap();
            e.trim().to_string()
        };

        if input != "yes" {
            println!("Goodbye! 🦀");
            break;
        }
    }
}
```

## Solutions

> Solutions are here at the very end. Make sure you tried each challenge yourself first!

### Solution: Pirate Name Generator

```rust
use std::io;

fn main() -> io::Result<()> {
    let stdin = io::stdin();

    let mut color = String::new();
    println!("Color of your favourite animal:");
    stdin.read_line(&mut color)?;
    let color = capitalize_first(color.trim());

    let mut body_part = String::new();
    println!("A body part:");
    stdin.read_line(&mut body_part)?;
    let body_part = body_part.trim().to_lowercase();

    println!("Cap'n {}{}", color, body_part);
    Ok(())
}

fn capitalize_first(s: &str) -> String {
    let mut chars = s.chars();
    match chars.next() {
        None => String::new(),
        Some(first) => {
            let upper: String = first.to_uppercase().collect();
            upper + chars.as_str()
        }
    }
}
```

### Solution: Tip Calculator

```rust
use std::io::{self, Write};

fn read_input(prompt: &str) -> String {
    print!("{prompt}");
    io::stdout().flush().unwrap();
    let mut input = String::new();
    io::stdin().read_line(&mut input).unwrap();
    input.trim().to_string()
}

fn main() -> io::Result<()> {
    let bill: f64 = read_input("Bill total ($): ")
        .parse()
        .expect("Please enter a number");

    let guests: u32 = read_input("Number of guests: ")
        .parse()
        .expect("Please enter a whole number");

    let tip_percent: f64 = read_input("Tip percentage: ")
        .parse()
        .expect("Please enter a number");

    let tip_total     = bill * (tip_percent / 100.0);
    let grand_total   = bill + tip_total;
    let total_per     = grand_total   / guests as f64;
    let tip_per       = tip_total     / guests as f64;
    let bill_per      = total_per - tip_per;

    println!("\n--- Receipt ---");
    println!("Total tip:              ${:.2}", tip_total);
    println!("Grand total:            ${:.2}", grand_total);
    println!("Per person (total):     ${:.2}", total_per);
    println!("Per person (no tip):    ${:.2}", bill_per);
    println!("Tip per person:         ${:.2}", tip_per);

    Ok(())
}
```

### Solution: Digit Sum

```rust
use std::io::{self, Write};

fn main() -> io::Result<()> {
    print!("Enter a two-digit number: ");
    io::stdout().flush()?;

    let mut input = String::new();
    io::stdin().read_line(&mut input)?;
    let input = input.trim();

    if input.len() != 2 {
        panic!("Error: please enter exactly a two-digit number!");
    }

    let first  = input.chars().nth(0).unwrap()
        .to_digit(10).expect("Not a valid digit");
    let second = input.chars().nth(1).unwrap()
        .to_digit(10).expect("Not a valid digit");

    println!("Digit sum: {}", first + second);
    Ok(())
}
```

### Solution: Step Counter

```rust
use std::io;

fn main() -> io::Result<()> {
    let stdin = io::stdin();
    let mut steps: Vec<i32> = Vec::new();

    loop {
        let mut input = String::new();
        println!("Enter step count (empty line to finish):");
        stdin.read_line(&mut input)?;
        let input = input.trim();

        if input.is_empty() {
            break;
        }

        match input.parse::<i32>() {
            Ok(value) => {
                println!("Recorded: {value}");
                steps.push(value);
            }
            Err(_) => println!("Invalid input, please enter a number."),
        }
    }

    if steps.is_empty() {
        println!("No data entered.");
        return Ok(());
    }

    let sum: i32 = steps.iter().sum();
    let average = sum / steps.len() as i32;
    println!("Average daily step count: {average}");
    Ok(())
}
```

### Solution: Leap Year Checker

```rust
use std::io::{self, Write};

fn is_leap_year(year: u32) -> bool {
    if year % 400 == 0 {
        true
    } else if year % 100 == 0 {
        false
    } else {
        year % 4 == 0
    }
}

fn main() {
    print!("Enter a year: ");
    io::stdout().flush().unwrap();

    let mut input = String::new();
    io::stdin().read_line(&mut input).unwrap();

    let year: u32 = input.trim().parse().expect("Please enter a valid year");

    if is_leap_year(year) {
        println!("{year} is a leap year.");
    } else {
        println!("{year} is not a leap year.");
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_leap_years() {
        assert!(is_leap_year(2000));
        assert!(is_leap_year(2024));
    }

    #[test]
    fn test_non_leap_years() {
        assert!(!is_leap_year(1900));
        assert!(!is_leap_year(2025));
    }
}
```

### Solution: FizzBuzz

```rust
fn fizz_buzz() {
    let mut fizz_count     = 0;
    let mut buzz_count     = 0;
    let mut fizzbuzz_count = 0;

    for number in 1..=100 {
        if number % 15 == 0 {
            println!("Fizz Buzz");
            fizzbuzz_count += 1;
        } else if number % 3 == 0 {
            println!("Fizz");
            fizz_count += 1;
        } else if number % 5 == 0 {
            println!("Buzz");
            buzz_count += 1;
        } else {
            println!("{number}");
        }
    }

    println!("\nFizz: {fizz_count}, Buzz: {buzz_count}, Fizz Buzz: {fizzbuzz_count}");
}

fn main() {
    fizz_buzz();
}
```

### Solution: Fix the Ownership Bugs

```rust
// Fix 1: `mut Vec<i32>` → `&mut Vec<i32>`
fn add_order(orders: &mut Vec<i32>, id: i32) {
    // Fix 2: `&orders.push(id)` → `orders.push(id)`
    orders.push(id);
}

fn remove_order(orders: &mut Vec<i32>, id: i32) {
    let mut index_to_remove = None;
    for (index, order_id) in orders.iter().enumerate() {
        // Fix 3: `order_id == id` → `*order_id == id` (dereference)
        if *order_id == id {
            index_to_remove = Some(index);
            break;
        }
    }
    if let Some(index) = index_to_remove {
        orders.remove(index);
    }
}

// Fix 4: `Vec<i32>` → `&Vec<i32>` (don't take ownership)
fn list_orders(orders: &Vec<i32>) {
    for order in orders {
        println!("Order ID: {order}");
    }
}

fn main() {
    let mut orders = Vec::new();
    // Fixes 5 & 6: `orders` → `&mut orders`
    add_order(&mut orders, 1);
    add_order(&mut orders, 2);

    println!("Current orders:");
    // Fix 7: `orders` → `&orders`
    list_orders(&orders);

    remove_order(&mut orders, 1);

    println!("Orders after removal:");
    list_orders(&orders);
}
```

### Solution: Ron's Spellbook

```rust
use std::io;

struct Spell {
    name: String,
    description: String,
}

struct Spellbook {
    spells: Vec<Spell>,
}

impl Spellbook {
    fn new() -> Self {
        Spellbook {
            spells: vec![
                Spell { name: "Expelliarmus".into(),       description: "Disarming Charm".into() },
                Spell { name: "Lumos".into(),              description: "Illumination Charm".into() },
                Spell { name: "Wingardium Leviosa".into(), description: "Levitation Charm".into() },
                Spell { name: "Accio".into(),              description: "Summoning Charm".into() },
                Spell { name: "Nox".into(),                description: "Extinguishing Charm".into() },
            ],
        }
    }
}

trait Write {
    fn add_spell(&mut self, spell: Spell);
    fn remove_spell(&mut self, name: &str);
}

trait Read {
    fn list_spells(&self);
    fn find_spell(&self, name: &str);
}

impl Write for Spellbook {
    fn add_spell(&mut self, spell: Spell) {
        self.spells.push(spell);
    }
    fn remove_spell(&mut self, name: &str) {
        self.spells.retain(|s| s.name != name);
    }
}

impl Read for Spellbook {
    fn list_spells(&self) {
        for spell in &self.spells {
            println!("- {}", spell.name);
        }
    }
    fn find_spell(&self, name: &str) {
        match self.spells.iter().find(|s| s.name == name) {
            Some(s) => println!("{}: {}", s.name, s.description),
            None    => println!("Spell '{}' not found.", name),
        }
    }
}

fn read_input(prompt: &str) -> String {
    use std::io::Write as IoWrite;
    print!("{prompt}");
    io::stdout().flush().unwrap();
    let mut input = String::new();
    io::stdin().read_line(&mut input).unwrap();
    input.trim().to_string()
}

fn main() {
    let mut book = Spellbook::new();

    loop {
        println!("\n1: Show spell | 2: List all | 3: Add | 4: Remove | exit: Quit");
        let action = read_input("> ");

        match action.as_str() {
            "1" => { let name = read_input("Spell name: "); book.find_spell(&name); }
            "2" => book.list_spells(),
            "3" => {
                let name = read_input("Name: ");
                let desc = read_input("Description: ");
                book.add_spell(Spell { name, description: desc });
                println!("Spell added.");
            }
            "4" => { let name = read_input("Spell to remove: "); book.remove_spell(&name); println!("Removed."); }
            "exit" => { println!("Mischief managed!"); break; }
            _ => println!("Unknown action."),
        }
    }
}
```

### Solution: Final Project – The Crust of Rust

`statement.rs`**:**

```rust
pub struct Statement {
    pub text: String,
    pub is_true: bool,
}

impl Statement {
    pub fn new(text: &str, is_true: bool) -> Self {
        Statement { text: text.to_string(), is_true }
    }

    pub fn check_answer(&self, answer: &str) -> bool {
        (answer == "true"  && self.is_true)
        || (answer == "false" && !self.is_true)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_correct_answer() {
        let s = Statement::new("Rust is great.", true);
        assert!(s.check_answer("true"));
        assert!(!s.check_answer("false"));
    }
}
```

`player.rs`**:**

```rust
pub struct Player {
    pub name: String,
    pub score: usize,
}

impl Player {
    pub fn new(name: &str) -> Self {
        Player { name: name.to_string(), score: 0 }
    }

    pub fn increment_score(&mut self) {
        self.score += 1;
    }
}
```

`hall_of_fame.rs`**:**

```rust
pub struct Entry {
    pub name: String,
    pub score: usize,
}

pub struct HallOfFame {
    entries: Vec<Entry>,
}

impl HallOfFame {
    pub fn new() -> Self {
        HallOfFame { entries: Vec::new() }
    }

    pub fn add_entry(&mut self, name: &str, score: usize) {
        self.entries.push(Entry { name: name.to_string(), score });
        self.entries.sort_by(|a, b| b.score.cmp(&a.score));
        self.entries.truncate(3);
    }

    pub fn display(&self) {
        println!("\n🏆 Hall of Fame 🏆");
        for (i, entry) in self.entries.iter().enumerate() {
            println!("{}. {} – {} points", i + 1, entry.name, entry.score);
        }
    }
}
```

`game.rs`**:**

```rust
use crate::hall_of_fame::HallOfFame;
use crate::player::Player;
use crate::statement::Statement;
use rand::seq::SliceRandom;
use std::io::{self, Write};

pub struct Game {
    statements: Vec<Statement>,
    hall_of_fame: HallOfFame,
}

impl Game {
    pub fn new(statements: Vec<Statement>) -> Self {
        Game { statements, hall_of_fame: HallOfFame::new() }
    }

    pub fn start(&mut self) {
        let name = read_input("Your name: ");
        let mut player = Player::new(&name);

        let mut indices: Vec<usize> = (0..self.statements.len()).collect();
        indices.shuffle(&mut rand::thread_rng());

        let mut won = true;

        for i in indices {
            let statement = &self.statements[i];
            println!("\n{}", statement.text);
            let answer = read_input("True or False? ");

            if statement.check_answer(&answer) {
                player.increment_score();
                println!("✓ Correct! Score: {}", player.score);
            } else {
                println!("✗ Wrong! Game over.");
                won = false;
                break;
            }
        }

        if won {
            println!("\n🎉 YOU WIN! All questions answered correctly!");
        }

        self.hall_of_fame.add_entry(&player.name, player.score);
        self.hall_of_fame.display();
    }
}

fn read_input(prompt: &str) -> String {
    print!("{prompt}");
    io::stdout().flush().unwrap();
    let mut input = String::new();
    io::stdin().read_line(&mut input).unwrap();
    input.trim().to_string()
}
```

_End of course. Happy coding! 🦀_
