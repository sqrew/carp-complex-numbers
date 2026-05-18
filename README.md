# carp-complex-numbers

A robust, pure-functional complex numbers library for the [Carp](https://github.com/carp-lang/Carp) programming language.

## Features

- **Standard Arithmetic**: Addition, subtraction, multiplication, and division.
- **Transcendental Functions**: `exp`, `ln`, `sqrt`, `pow`, and `powi` (using exponentiation by squaring).
- **Trigonometry**: `sin`, `cos`, `tan` and their inverse/hyperbolic counterparts.
- **Numerical Stability**: Robust implementations for `abs` and `sqrt` to prevent premature overflow/underflow.
- **Convenience**: Polar coordinate support and scalar operations.
- **Testing**: Comprehensive test suite verifying mathematical identities and branch correctness.

## Installation

1. Clone this repository into your project's `libs` directory or a location in your Carp load path:
   ```bash
   git clone https://github.com/sqrew/carp-complex-numbers
   ```
2. Load it in your Carp file:
   ```clojure
   (load "carp-complex-numbers/complex.carp")
   (use Complex)
   ```

## Usage Examples

### Basic Arithmetic
```clojure
(use Complex)

(defn main []
  (let [c1 (Complex.init 1.0 2.0)
        c2 (Complex.init 3.0 4.0)
        sum (Complex.+ &c1 &c2)
        prod (Complex.* &c1 &c2)]
    (IO.println &(Complex.str &prod)))) ; "-5.0 + 10.0i"
```

### Complex Exponentials and Identities
```clojure
(let [pi 3.1415926535
      euler (Complex.exp &(Complex.from-imag pi))]
  (IO.println &(Complex.str &euler))) ; "-1.0 + 0.0i" (approx)
```

### Powers and Roots
```clojure
(let [z (Complex.init 0.0 -4.0)
      root (Complex.sqrt &z)]
  (IO.println &(Complex.str &root))) ; "1.414213 - 1.414213i"
```

## Running Tests

To run the internal test suite:
```bash
carp -b tests/complex_tests.carp && ./out/Untitled
```

## License

This project is licensed under the MIT License.
