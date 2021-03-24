# Web Assembly

## Resources to Learn

- [Web Assembly Book](https://rustwasm.github.io/docs/book/)

## Programs Needed

We need to install the following programs to compile to WASM with Rust.

- [WASM Pack](https://rustwasm.github.io/wasm-pack/installer/)

## Cargo.toml

```toml
[package]
authors = ["Brooks Patton <brooks@brookzerker.com>"] # This is a comment
edition = "2018"
name = "wasm-game-of-life"
version = "0.1.0"

[dependencies]
# required for wasm projects
wasm-bindgen = "0.2.63"
web-sys = { version = "0.3.45", features = ['Document', 'Window', 'Element', 'HtmlElement', 'Node', 'console'] }

# These are crates that are compatible with wasm projects
rand = { version="0.7.3", features= ["wasm-bindgen"] }

[lib]
# https://doc.rust-lang.org/reference/linkage.html
# These output library files that are required by the linker in wasm-pack
crate-type = ["cdylib", "rlib"]

[profile.release]
# Optimize for code size
opt-level = "s"

[package.metadata.wasm-pack.profile.release]
# By default wasm-pack builds for release mode, this will turn off optimizations for release mode
# We won't get very much out of it, so we won't miss the release optimizations when building for real
# Some optimizations are still happening
wasm-opt = false
```

## Hello world

```rust
use wasm_bindgen::prelude::*;

// Tells compiler to make this available to the javascript code
#[wasm_bindgen]
// Binding the native javascript functions for use in rust code
extern "C" {
    // Declaring alert function signature so that we can use it elsewere
    // Note that this looks like a trait definition
    fn alert(string: &str);
}

#[wasm_bindgen]
// alert the page is only available directly from javascript because its public.
pub fn alert_the_page(string: &str) {
    // we can call the function signature declared above just like normal functions.
    alert(string);
}

// This is still required even though its a private function because we want this code to be included in the wasm file
#[wasm_bindgen]
// Because this is a private function, it will not be available to directly call from javascript
fn get_name() -> String {
    "hello world".to_owned()
}

#[wasm_bindgen]
// Tells the compiler that this is represented as a C struct
// wasm-pack auto puts this in so we don't need it in our code
#[repr(C)]
// Structs are seen as classes in javascript. They don't have constructors, so one will have to be created
pub struct Universe {
    width: u32,
    height: u32,
    cells: Vec<Cell>,
}

// We put this on the impl block instead of each of the functions. Therefore all of these functions will be included in the wasm file
#[wasm_bindgen]
impl Universe {
    // This is our constructor that will be called in javascript as `Universe.new(64);`. It isn't possible to create a constructor that uses the `new` keyword in javascript
    pub fn new(size: u32) -> Self {
        let mut cells = vec![Cell::Dead; (size * size) as usize];

        Self {
            width: size,
            height: size,
            cells,
        }
    }
}
```

## Representations

The following representations are available in the code.

- `#[repr(C)]`
- `#[repr(u8)]`

## browser

We need to create a `www` folder where the web part will live.

### index.html

```html

```

### bootstrap.js

```javascript
import("./index.js").catch((e) =>
  console.error("Error importing `index.js`:", e)
);
```

### package.json

```json
{
  "name": "meetup_obs_overlay",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "cypress run",
    "dev": "webpack --config webpack.config.js serve"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/brooks-builds/meetup_obs_overlay.git"
  },
  "author": "Brooks Patton",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/brooks-builds/meetup_obs_overlay/issues"
  },
  "homepage": "https://github.com/brooks-builds/meetup_obs_overlay#readme",
  "devDependencies": {
    "copy-webpack-plugin": "^6.3.2",
    "cypress": "^5.6.0",
    "html-webpack-plugin": "^4.5.0",
    "webpack": "^5.6.0",
    "webpack-cli": "^4.2.0",
    "webpack-dev-server": "^3.11.0"
  }
}
```

### webpack config

```javascript
const CopyWebpackPlugin = require("copy-webpack-plugin");
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  entry: "./bootstrap.js",
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: "bootstrap.js",
  },
  mode: "development",
  plugins: [new HtmlWebpackPlugin({ template: "./index.html" })],
  devServer: {
    liveReload: true,
  },
};
```

### Logging to the console

```rust
console::log_1(&meetup_title.into());
```
