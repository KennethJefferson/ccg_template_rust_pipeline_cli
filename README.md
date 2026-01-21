# Rust CLI Template

A standardized template for building Rust command-line applications with parallel processing and PowerShell pipeline integration.

## Purpose

This template provides consistent patterns extracted from production Rust CLI tools to ensure:

- **Consistent argument ordering** for predictable PowerShell usage
- **Parallel processing architecture** using tokio and async channels
- **Standardized progress reporting** with indicatif
- **Proper error handling** with anyhow
- **Pipeline-friendly exit codes** for automation

## Quick Start

1. Read `CLAUDE_PROMPT.md` for the copy-paste prompt
2. Replace placeholders with your tool's specifics
3. Give the prompt to Claude to generate your CLI application

## Template Contents

| File | Description |
|------|-------------|
| `RUST_CLI_TEMPLATE.md` | Complete technical reference with code snippets |
| `CLAUDE_PROMPT.md` | Ready-to-use prompt for generating new CLI tools |
| `Usage.md` | End-user documentation template |
| `CLAUDE.md` | Project instructions for Claude |

## Standardized Architecture

### Argument Order

```
tool -i "[input1 input2 dir]" -o output_dir -r -w 8 -v
```

| Flag | Long | Required | Description |
|------|------|----------|-------------|
| `-i` | `--input` | Yes | Input files/dirs with bracket syntax |
| `-o` | `--output` | No | Output directory |
| `-r` | `--recursive` | No | Recursive directory traversal |
| `-w` | `--workers` | No | Parallel workers (default: CPU cores) |
| `-v` | `--verbose` | No | Verbose output |

### Dependencies

```toml
[dependencies]
clap = { version = "4.4", features = ["derive"] }
tokio = { version = "1.35", features = ["full"] }
async-channel = "2.1"
indicatif = "0.17"
console = "0.15"
anyhow = "1.0"
walkdir = "2.4"
num_cpus = "1.16"
```

### Progress Bar Style

```
  [spinner] [00:00:05] [████████████████████████████████████████] 42/42 (0s)
  [spinner] Worker 0: processing.txt
  [spinner] Worker 1: idle
```

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | All files processed successfully |
| `1` | One or more files failed |

## Projects Using This Template

- FileAssetBuilder
- FileOptimizer
- HtmlToMarkdown
- url2md

## License

MIT
