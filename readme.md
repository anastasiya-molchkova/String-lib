# C String & Sprintf Library

A static C library (`custom_string.a`) reimplementing standard `<string.h>` memory/string manipulation routines, extended C#-inspired string utilities (`to_upper`, `to_lower`, `insert`, `trim`), and a custom `sprintf` formatting engine without relying on standard formatting libraries.

## Tech Stack
* **Language:** C (C11, compiled with `-Wall -Wextra -Werror`)
* **Testing & Memory Check:** Check (`libcheck`, `checkmk`), `gcov`, `lcov`, Valgrind / `leaks`
* **Build & Static Analysis:** GNU Make, `cppcheck`, `clang-format`

## Key Engineering Highlights
* **Floating-Point Formatting Engine (`%f`, `%e`, `%E`, `%g`, `%G`):** Implemented custom floating-point to string conversion without `<math.h>`, supporting `double` and `long double` (`L`), scientific notation exponent calculation, precision-based rounding, trailing-zero stripping (`#` flag), and `NaN`/`±Inf` edge cases.
* **Format Specifier Parser & Layout Wrapper:** Built a format parser and alignment engine supporting flags (`-`, `+`, ` `, `#`, `0`), dynamic width/precision (`*`), and length modifiers (`h`, `l`, `L`) across character, string, signed/unsigned integer, octal, hexadecimal, and pointer specifiers.
* **String & Memory Primitives:** Implemented core memory/string functions (`memchr`, `memcmp`, `memcpy`, `memset`, `strtok`, `strcspn`, `strpbrk`, etc.), cross-platform `strerror` tables (Linux/macOS), and dynamic string helpers (`trim`, `insert`, `to_upper`, `to_lower`).
* **Automated Testing & Coverage:** Validated behavioral parity against standard `libc` functions using extensive `checkmk` unit tests, HTML coverage reports (`gcov`/`lcov`), static analysis (`cppcheck`), and memory leak checks.

## Quick Start

### Prerequisites
* GCC compiler and GNU Make
* `check` (`libcheck-dev`) and `lcov` (for unit tests and coverage reports)

### Build & Test
```bash
# Build the static library
make

# Run unit tests against standard libc behavior
make test

# Generate HTML code coverage report
make gcov_report
```