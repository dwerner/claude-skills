# Fix Compiler Warnings

When you see compiler warnings in build output, immediately fix them to prevent token bloat in subsequent builds.

## Common Rust Warnings

### Unused Imports
```rust
warning: unused import: `foo::Bar`
```
**Fix**: Remove the unused import from the use statement.

### Unused Variables
```rust
warning: unused variable: `x`
```
**Fix**: Either use the variable or prefix with underscore: `_x`

### Dead Code
```rust
warning: function is never used
```
**Fix**: Remove the function or add `#[allow(dead_code)]` if intentionally unused.

## Approach

1. Run `cargo build` or `cargo clippy`
2. If warnings appear, fix them immediately
3. Rebuild to verify warnings are gone
4. Continue with the task

## Why This Matters

- Each warning adds ~50-200 tokens to every subsequent build
- In a long session, warnings can consume thousands of tokens
- Clean builds make it easier to spot new issues
- Professional code quality
