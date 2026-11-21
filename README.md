# Geometrical Shapes

A Rust project for drawing geometric shapes on an image using the `raster` crate. The project explores Rust traits, structs, modules, references, and basic drawing algorithms.

## 📌 Project Overview

The goal of this project is to create and draw different geometric shapes on an image. Each shape is represented by a structure and implements drawing behavior through traits.

The generated image is saved as `image.png`.

## 🎨 Supported Shapes

- **Point** — Represents a single coordinate.
- **Line** — Connects two points.
- **Triangle** — Connects three points.
- **Rectangle** — Defined by two opposite corners.
- **Circle** — Defined by a center point and a radius.


## 🛠️ Technologies

- Rust
- `raster` — Image creation and pixel manipulation.


## 📚 Concepts Practiced

- Structs and implementations (`struct`, `impl`)
- Traits and trait implementations
- Modules and code organization
- References and mutable references
- Random number generation
- Drawing algorithms
- Unit testing

## 🚀 Usage

Run the project using Cargo:

```bash
cargo run
```

The program creates an image, draws different geometric shapes on it, and saves the result as:

```text
image.png
```

## 🧪 Tests

Run the unit tests with:

```bash
cargo test
```

Tests cover random coordinate generation, shape initialization, reversed rectangle coordinates, and edge cases.

## 📁 Project Structure

```text
drawing/
├── Cargo.toml
├── README.md
└── src/
    ├── main.rs
    └── geometrical_shapes/
        ├── mod.rs
        ├── point.rs
        ├── line.rs
        ├── circle.rs
        ├── rectangle.rs
        ├── traits.rs
        └── triangle.rs
```

## 🎯 Objective

Learn how to organize a Rust project and implement reusable geometric drawing logic while exploring traits, ownership, references, and algorithms.

---

## 👤 Author

Developed by **Ouaaitalla** and **Otalhaou**.