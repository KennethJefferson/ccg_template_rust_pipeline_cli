# Claude Prompt for New Rust CLI Applications

Copy and paste the prompt below when asking Claude to create a new Rust CLI tool.

---

## The Prompt

```
Create a Rust CLI application called [TOOL_NAME] that [DESCRIPTION].

Follow these architectural requirements exactly:

## CLI Arguments (clap derive, this exact order)
1. `-i, --input` (required) - Bracket syntax: `"[item1 item2 dir]"` or single path
2. `-o, --output` (optional) - Output directory
3. `-r, --recursive` (optional, flag) - Recursive directory traversal
4. `-w, --workers` (optional) - Parallel workers, default to CPU cores
5. `-v, --verbose` (optional, flag) - Verbose output

Use custom `parse_bracket_input` function to parse `[item1 item2 ...]` syntax.

## Dependencies (Cargo.toml)
- clap = { version = "4.4", features = ["derive"] }
- tokio = { version = "1.35", features = ["full"] }
- async-channel = "2.1"
- indicatif = "0.17"
- console = "0.15"
- anyhow = "1.0"
- walkdir = "2.4"
- num_cpus = "1.16"

## Parallelism Pattern
- Use tokio async runtime with `#[tokio::main]`
- Use `async_channel::bounded` for work queue (MPMC)
- Use `tokio::sync::mpsc` for results (MPSC)
- Spawn workers with `tokio::spawn`
- Use `Arc<Stats>` with `AtomicUsize` for lock-free counters

## Progress Bars (indicatif)
- Main bar: `{spinner:.green} [{elapsed_precise}] [{bar:40.cyan/blue}] {pos}/{len} ({eta})`
- Worker spinners with rotating colors (magenta, cyan, blue, green, yellow, red, white, bright.magenta)
- Progress chars: `"█▓▒░"`

## Error Handling
- Use `anyhow::Result` with `.context()` for all fallible operations
- Workers return enum: `WorkResult::Success/Skipped/Failed`
- Never panic in workers

## Main Structure (three phases)
1. **[1/3] Configuration** - Display settings
2. **[2/3] Discovery** - Find files, early exit if empty
3. **[3/3] Summary** - Stats with succeeded/skipped/failed counts

## Exit Codes
- 0 = all succeeded
- 1 = any failures (use `std::process::exit(1)`)

## Styling (console crate)
- success: green bold
- warning: yellow
- error: red bold
- info: cyan
- Symbols: ✓ (success), ✗ (failure), ⚠ (warning)

The input file type is [FILE_EXTENSION] and output should be [OUTPUT_FORMAT].
```

---

## Example Usage

### Creating a JSON to YAML converter:

```
Create a Rust CLI application called json2yaml that converts JSON files to YAML format.

Follow these architectural requirements exactly:
[... rest of template ...]

The input file type is .json and output should be .yaml files in the same location (or --output directory if specified).
```

### Creating an image resizer:

```
Create a Rust CLI application called img-resize that resizes images to specified dimensions.

Follow these architectural requirements exactly:
[... rest of template ...]

Add these additional arguments after -v:
- `--width` (optional) - Target width in pixels
- `--height` (optional) - Target height in pixels
- `--quality` (optional) - JPEG quality 1-100, default 85

The input file type is .jpg/.jpeg/.png and output should be resized images with _resized suffix.
```

---

## Quick Reference Card

| Aspect | Standard |
|--------|----------|
| Args order | `-i`, `-o`, `-r`, `-w`, `-v` |
| Input syntax | `"[item1 item2 dir]"` |
| Parallelism | tokio + async_channel |
| Progress | indicatif with `█▓▒░` |
| Errors | anyhow + WorkResult enum |
| Stats | AtomicUsize in Arc |
| Exit | 0 success, 1 failure |
| Workers | Default to `num_cpus::get()` |
