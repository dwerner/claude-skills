---
name: Rust Build
description: Compile Rust projects with cargo. Use this whenever building Rust code with cargo build, cargo test, etc. Redirects verbose output to log file and shows clean summary. Automatically investigates errors.
allowed-tools: [Bash, Read]
---

# Rust Build Skill

This skill handles Rust compilation cleanly by redirecting verbose output to a log file and showing only essential information.

## When to Use

Use this skill automatically whenever:
- User asks to build, compile, or run cargo commands
- Keywords: "cargo build", "cargo test", "cargo check", "build rust", "compile"
- Building with any profile (--release, --debug)
- Building specific packages (-p package-name)

## Instructions

### 1. Build Setup

Before running cargo:
- Determine the cargo command and arguments from user request
- Set log file path: `cargo-build.log` in current directory
- Show brief status: "Building Rust project..."

### 2. Execute Build

Run cargo with output redirected to log:

```bash
cargo [ARGS] > cargo-build.log 2>&1
```

**Important**: Capture the exit code immediately after the command.

### 3. Handle Results

**On Success (exit code 0):**
- Show: "✓ Build complete"
- If warnings exist, mention: "Build completed with warnings (see cargo-build.log)"
- Show binary sizes if built (ls -lh target/release/ or target/debug/)

**On Failure (exit code != 0):**
- Show: "✗ Build failed"
- **Automatically read the log file** to find the error
- Extract and show:
  - The error message(s)
  - File and line number where error occurred
  - Suggestion for what might be wrong
- Show: "Full log: cargo-build.log"

### 4. Error Investigation

When build fails, read the log and look for:
- Lines containing "error:" or "error[E####]"
- The file path and line number (format: `path/file.rs:line:col`)
- The error message
- Any helpful context from surrounding lines

Present errors clearly:
```
Error in src/main.rs:42:
  error[E0425]: cannot find value `x` in this scope
```

## Examples

**User request:** "Build in release mode"
```
Building Rust project...
[cargo build --release runs, output to cargo-build.log]
✓ Build complete
Binary sizes:
  erigon-bridge: 18M
  phaser-query: 30M
```

**User request:** "Cargo build -p erigon-bridge"
```
Building erigon-bridge package...
[cargo build -p erigon-bridge runs]
✗ Build failed

Error in crates/erigon-bridge/src/bridge.rs:158:
  error[E0425]: cannot find value `config` in this scope

Full log: cargo-build.log
```

## Notes

- Always redirect stdout AND stderr to the log (use `2>&1`)
- Check exit code immediately: `cargo build > log 2>&1; EXIT_CODE=$?`
- Don't show the massive cargo compilation output to user
- Only show the log contents when there's an error
- Keep success messages brief and informative
