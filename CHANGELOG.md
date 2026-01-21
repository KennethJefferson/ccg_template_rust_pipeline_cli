# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-01-20

### Added

- Initial release of Rust CLI Template
- `RUST_CLI_TEMPLATE.md` - Comprehensive technical reference with:
  - Standard CLI argument structure and ordering
  - Bracket input syntax parser
  - Progress bar implementation with indicatif
  - Parallel worker architecture using tokio and async_channel
  - Error handling patterns with anyhow
  - Styling system with console crate
  - File discovery patterns with walkdir
  - Three-phase main entry point structure
- `CLAUDE_PROMPT.md` - Ready-to-use prompt for generating new CLI tools
- `Usage.md` - End-user documentation for tools built from this template
- `CLAUDE.md` - Project instructions for Claude Code
- `README.md` - Project overview and quick start guide

### Architecture Decisions

- Standardized argument order: `-i`, `-o`, `-r`, `-w`, `-v` for PowerShell compatibility
- Chose tokio + async_channel over rayon for consistent async patterns
- Adopted anyhow over `Result<T, String>` for better error context
- Defined WorkResult enum pattern for worker outcomes
- Set CPU cores as default worker count
- Established exit code 1 for any failures (pipeline integration)

### Derived From

Patterns extracted and standardized from:
- FileAssetBuilder
- FileOptimizer
- HtmlToMarkdown
- url2md
