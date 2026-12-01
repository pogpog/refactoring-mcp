---
tags: [design-patterns, structural, example]
date_created: 2026-11-27
---

# Decorator in Rust

**Decorator** Lets you attach new behaviors to objects by placing these objects inside special wrapper objects that contain the behaviors.

[Learn more about Decorator](../../Decorator.md)

## Input streams decoration

There is a ***practical example*** in Rust’s standard library for input/output operations.

A buffered reader decorates a vector reader adding buffered behavior.

```rust
let mut input = BufReader::new(Cursor::new("Input data"));
input.read(&mut buf).ok();
```

#### main.rs

```rust
use std::io::{BufReader, Cursor, Read};

fn main() {
    let mut buf = [0u8; 10];

    // A buffered reader decorates a vector reader which wraps input data.
    let mut input = BufReader::new(Cursor::new("Input data"));

    input.read(&mut buf).ok();

    print!("Read from a buffered reader: ");

    for byte in buf {
        print!("{}", char::from(byte));
    }

    println!();
}
```

### Output

```text
Read from a buffered reader: Input data
```
