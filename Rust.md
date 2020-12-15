# Rust

## Libraries

### Serde JSON

In the cargo.toml file add this

`serde = { version = "1.0.117", features = ["derive"] }`

#### Writing our own Serializer/Deserializer

## Tools

### Cargo Generate

## Traits

### Adding Derive Debug to a trait

```rust
pub trait MyTrait
  where
    Self: std::fmt::Debug
 {
  fn do_something(&self);
}
```