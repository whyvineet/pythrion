# Pythrion

**A Rust-based, strictly typed, ahead-of-time compiler for Python.**

Pythrion is an experimental compiler project that aims to compile standard Python source files (`.py`) into native executables.

The goal is to retain familiar Python syntax while introducing strict compile-time type checking and native code generation.

> **Project status:** Early development. Not ready for general use.

## Vision

Pythrion aims to bridge the gap between Python's developer-friendly syntax and the performance potential of native compilation.

The project aims to:

- Support standard Python `.py` files with type annotations.
- Enforce strict static type checking at compile time.
- Detect type-related errors before execution.
- Generate native machine code and standalone executables.
- Provide clear and useful compiler diagnostics.
- Gradually support more of the Python language.

## Example

The intended programming experience uses familiar Python syntax:

```python
def calculate(a: int, b: int) -> int:
    result: int = a + b
    return result


def main() -> None:
    answer: int = calculate(20, 22)
    print(answer)
```

## **License**

To be decided.
