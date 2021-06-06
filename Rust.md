# Rust

## Comparing Floats

When comparing floating point numbers like

```rust
let one = 1.0;
let another_one = 1.0;
if one == another_one {
  // do something
}
```

There is the possibility of a floating point rounding error that can cause false positives or negatives. We can use the EPSILON constant to check for a range instead of direct equality

```rust
let one = 1.0;
let another_one = 1.0;
let difference = one - another_one
if difference.abs() < f32::EPSILON {
  // do something
}
```