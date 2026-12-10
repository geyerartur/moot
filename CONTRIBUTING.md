
# Contributing

Thank you for your interest in contributing to moot!

## Development setup

Requirements:

- C11-compatible compiler
- CMake 3.21+
- Git
- clang-format

Clone the repository:

```bash
git clone https://github.com/geyerartur/moot.git
cd moot
```

Configure and build:

```bash
cmake -S . -B build
cmake --build build
```

## Code style

- Follow the repository's `.clang-format` configuration.
- Use C11.
- Keep public headers in `include/`.
- Keep implementation files in `src/`.
- Avoid unnecessary dependencies.
- Prefer explicit ownership and lifetime documentation.
- Keep backend-specific code separate from core functionality.

Run clang-format before submitting changes:

```bash
clang-format -i <file>
```

## Commits

Use conventional commits:

- `feat`: introduce a feature
- `fix`: fix a bug
- `refactor`: restructure code without changing behavior
- `docs`: documentation changes
- `test`: add or modify tests
- `build`: build system changes
- `ci`: CI/CD changes
- `chore`: maintenance tasks

Example:

```text
feat: add basic button widget
```

## Pull requests

1. Keep changes focused.
2. Ensure the project builds successfully.
3. Run the test suite.
4. Format modified source files.
5. Explain the motivation and behavior of your changes.

## Reporting issues

Use the GitHub issue templates for bug reports and feature requests.
