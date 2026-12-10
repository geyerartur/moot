
# moot

A lightweight C11 game UI library with a simple, extensible widget system.

## Overview

moot is a game-oriented UI library designed to provide reusable interface
components without imposing a heavyweight framework or engine dependency.

The library currently targets raylib as its first rendering backend.

## Features

- [ ] Widget system
- [ ] Layout system
- [ ] Input handling
- [ ] Rendering abstraction
- [ ] Theme support
- [ ] raylib backend
- [ ] Single-header distribution

## Requirements

- C11-compatible compiler
- CMake 3.21+
- raylib (when using the raylib backend)

## Building

```bash
git clone https://github.com/geyerartur/moot.git
cd moot

cmake -S . -B build
cmake --build build
```

## Usage

Documentation and usage examples will be added as the API stabilizes.

## License

moot is licensed under the MIT License. See [LICENSE](LICENSE).
