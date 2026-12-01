---
tags: [design-patterns, creational, example]
date_created: 2026-11-27
---

# Prototype in Rust

**Prototype** Lets you copy existing objects without making your code dependent on their classes.

[Learn more about Prototype](../../Prototype.md)

## Built-in *Clone* trait

Rust has a built-in `std::clone::Clone` trait with many implementations for various types (via `#[derive(Clone)]`). Thus, the Prototype pattern is ready to use out of the box.

#### main.rs

```rust
#[derive(Clone)]
struct Circle {
    pub x: u32,
    pub y: u32,
    pub radius: u32,
}

fn main() {
    let circle1 = Circle {
        x: 10,
        y: 15,
        radius: 10,
    };

    // Prototype in action.
    let mut circle2 = circle1.clone();
    circle2.radius = 77;

    println!("Circle 1: {}, {}, {}", circle1.x, circle1.y, circle1.radius);
    println!("Circle 2: {}, {}, {}", circle2.x, circle2.y, circle2.radius);
}
```

### Output

```text
Circle 1: 10, 15, 10
Circle 2: 10, 15, 77
```
