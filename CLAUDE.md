# CLAUDE.md - Project Instructions

This is a Rust CLI application template for building pipeline-compatible command-line tools.

## Project Overview

This template provides standardized patterns for creating Rust CLI applications that integrate seamlessly with PowerShell pipelines. It defines consistent argument ordering, parallel processing architecture, progress reporting, and error handling.

## Key Files

- `RUST_CLI_TEMPLATE.md` - Complete technical reference with code snippets
- `CLAUDE_PROMPT.md` - Copy-paste prompt for creating new CLI tools
- `Usage.md` - End-user usage documentation

## Architecture Standards

### CLI Arguments (Canonical Order)
1. `-i, --input` (required) - Input with bracket syntax support
2. `-o, --output` (optional) - Output directory
3. `-r, --recursive` (optional) - Recursive traversal
4. `-w, --workers` (optional) - Parallel workers (default: CPU cores)
5. `-v, --verbose` (optional) - Verbose output

### Technology Stack
- **CLI Parsing**: clap 4.4 with derive macros
- **Async Runtime**: tokio with full features
- **Work Queue**: async_channel (bounded MPMC)
- **Results Channel**: tokio::sync::mpsc
- **Progress**: indicatif with MultiProgress
- **Styling**: console crate
- **Errors**: anyhow with context
- **File Traversal**: walkdir

### Patterns to Follow
- Three-phase main structure: Config -> Process -> Summary
- Lock-free stats with AtomicUsize
- WorkResult enum for worker outcomes (Success/Skipped/Failed)
- Exit code 1 on any failures
- Bracket input syntax: `"[item1 item2 dir]"`

## When Modifying This Template

- Maintain argument order for PowerShell compatibility
- Keep progress bar template consistent across tools
- Use the standardized Styles struct for colors
- Always return proper exit codes

## Creating New CLI Tools

Use the prompt in `CLAUDE_PROMPT.md` when asking Claude to create new Rust CLI applications based on this template.
