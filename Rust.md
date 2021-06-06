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

There is the possibility of a floating point rounding error that can cause false positives or negatives. We can use a custom error constant to check for a range instead of direct equality

```rust
const ERROR_RANGE: f32 = 0.000001;
let one = 1.0;
let another_one = 1.0;
let difference = one - another_one
if difference.abs() < ERROR_RANGE {
  // do something
}
```