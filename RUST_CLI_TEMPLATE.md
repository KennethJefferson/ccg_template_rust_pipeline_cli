# Rust CLI Application Template

Use this template when creating new Rust CLI applications for PowerShell pipeline integration. This ensures consistency across all CLI tools in the ecosystem.

---

## Core Dependencies (Cargo.toml)

```toml
[dependencies]
# CLI argument parsing
clap = { version = "4.4", features = ["derive"] }

# Async runtime and channels
tokio = { version = "1.35", features = ["full"] }
async-channel = "2.1"

# Progress bars and terminal styling
indicatif = "0.17"
console = "0.15"

# Error handling
anyhow = "1.0"

# File traversal
walkdir = "2.4"

# Regex (if needed for content processing)
regex = "1.10"
lazy_static = "1.4"

# CPU detection for default worker count
num_cpus = "1.16"
```

---

## Standard Argument Structure

### Argument Order (Canonical)

Arguments MUST follow this exact order for PowerShell pipeline compatibility:

1. **`-i, --input`** (required) - Input source(s) with bracket syntax support
2. **`-o, --output`** (optional) - Output destination
3. **`-r, --recursive`** (optional, flag) - Enable recursive directory traversal
4. **`-w, --workers`** (optional) - Number of parallel workers
5. **`-v, --verbose`** (optional, flag) - Enable verbose output

### Implementation

```rust
use clap::Parser;
use std::path::PathBuf;

fn num_cpus() -> usize {
    num_cpus::get()
}

#[derive(Parser, Debug)]
#[command(name = "your-tool-name")]
#[command(author = "Your Name")]
#[command(version = "0.1.0")]
#[command(about = "Brief description of what the tool does")]
#[command(after_help = r#"EXAMPLES:
  your-tool -i file.ext
  your-tool -i "C:\path\file.ext"
  your-tool -i "C:\path" -r
  your-tool -i "[file1.ext file2.ext dir1]" -r -w 4
  your-tool -i "[C:\path1 D:\path2]" -r -o "C:\output" -w 8
"#)]
struct Args {
    /// Input: file, directory, or bracketed list "[item1 item2 ...]"
    #[arg(short, long, required = true, value_parser = parse_bracket_input, num_args = 1..)]
    input: Vec<Vec<PathBuf>>,

    /// Output directory (default: same location as input)
    #[arg(short, long)]
    output: Option<PathBuf>,

    /// Recursive search (for directories)
    #[arg(short, long, default_value_t = false)]
    recursive: bool,

    /// Number of parallel workers (default: CPU cores)
    #[arg(short, long, default_value_t = num_cpus())]
    workers: usize,

    /// Verbose output
    #[arg(short, long, default_value_t = false)]
    verbose: bool,
}
```

### Bracket Input Parser

```rust
fn parse_bracket_input(s: &str) -> Result<Vec<PathBuf>, String> {
    let trimmed = s.trim();

    if trimmed.starts_with('[') && trimmed.ends_with(']') {
        let inner = &trimmed[1..trimmed.len() - 1];
        let paths: Vec<PathBuf> = inner
            .split_whitespace()
            .map(PathBuf::from)
            .collect();

        if paths.is_empty() {
            return Err("Empty input list".to_string());
        }
        Ok(paths)
    } else {
        Ok(vec![PathBuf::from(trimmed)])
    }
}
```

---

## Progress Bar Implementation

### Standard Template

```rust
use indicatif::{MultiProgress, ProgressBar, ProgressStyle};

fn create_progress_bars(total_files: usize, num_workers: usize) -> (MultiProgress, ProgressBar, Vec<ProgressBar>) {
    let multi = MultiProgress::new();

    // Main progress bar
    let main_pb = multi.add(ProgressBar::new(total_files as u64));
    main_pb.set_style(
        ProgressStyle::with_template(
            "  {spinner:.green} [{elapsed_precise}] [{bar:40.cyan/blue}] {pos}/{len} ({eta})"
        )
        .unwrap()
        .progress_chars("█▓▒░")
    );
    main_pb.enable_steady_tick(std::time::Duration::from_millis(100));

    // Worker spinners
    let worker_spinners: Vec<ProgressBar> = (0..num_workers)
        .map(|id| {
            let pb = multi.add(ProgressBar::new_spinner());
            let color = match id % 8 {
                0 => "magenta",
                1 => "cyan",
                2 => "blue",
                3 => "green",
                4 => "yellow",
                5 => "red",
                6 => "white",
                _ => "bright.magenta",
            };
            pb.set_style(
                ProgressStyle::with_template(&format!(
                    "  {{spinner:.{}}} Worker {}: {{msg}}",
                    color, id
                ))
                .unwrap()
            );
            pb.set_message("idle");
            pb.enable_steady_tick(std::time::Duration::from_millis(80));
            pb
        })
        .collect();

    (multi, main_pb, worker_spinners)
}
```

### Progress Bar Template Tokens

| Token | Description |
|-------|-------------|
| `{spinner:.color}` | Animated spinner with color |
| `{elapsed_precise}` | Elapsed time (HH:MM:SS) |
| `{bar:40.cyan/blue}` | 40-char bar, cyan filled, blue unfilled |
| `{pos}/{len}` | Current/total count |
| `{eta}` | Estimated time remaining |
| `{msg}` | Dynamic message (for spinners) |

---

## Parallel Worker Architecture

### Work Queue Pattern

```rust
use async_channel::{bounded, Receiver, Sender};
use tokio::sync::mpsc;
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

// Work item sent to workers
struct WorkItem {
    input_path: PathBuf,
    output_path: PathBuf,
}

// Result returned from workers
enum WorkResult {
    Success { input: PathBuf, output: PathBuf },
    Skipped { input: PathBuf, reason: String },
    Failed { input: PathBuf, error: String },
}

// Thread-safe statistics
struct Stats {
    files_processed: AtomicUsize,
    files_succeeded: AtomicUsize,
    files_skipped: AtomicUsize,
    files_failed: AtomicUsize,
}

impl Stats {
    fn new() -> Self {
        Self {
            files_processed: AtomicUsize::new(0),
            files_succeeded: AtomicUsize::new(0),
            files_skipped: AtomicUsize::new(0),
            files_failed: AtomicUsize::new(0),
        }
    }
}
```

### Worker Implementation

```rust
async fn worker(
    id: usize,
    work_rx: Receiver<WorkItem>,
    result_tx: mpsc::Sender<WorkResult>,
    spinner: ProgressBar,
    stats: Arc<Stats>,
) {
    while let Ok(item) = work_rx.recv().await {
        let filename = item.input_path
            .file_name()
            .unwrap_or_default()
            .to_string_lossy();

        spinner.set_message(format!("{}", filename));

        // Process the work item
        let result = process_item(&item).await;

        // Update stats
        stats.files_processed.fetch_add(1, Ordering::Relaxed);
        match &result {
            WorkResult::Success { .. } => {
                stats.files_succeeded.fetch_add(1, Ordering::Relaxed);
            }
            WorkResult::Skipped { .. } => {
                stats.files_skipped.fetch_add(1, Ordering::Relaxed);
            }
            WorkResult::Failed { .. } => {
                stats.files_failed.fetch_add(1, Ordering::Relaxed);
            }
        }

        spinner.set_message("idle");
        let _ = result_tx.send(result).await;
    }

    spinner.finish_and_clear();
}
```

### Processing Orchestration

```rust
async fn process_files(
    work_items: Vec<WorkItem>,
    num_workers: usize,
    verbose: bool,
) -> anyhow::Result<(Vec<WorkResult>, Arc<Stats>)> {
    let total_files = work_items.len();
    let stats = Arc::new(Stats::new());

    // Create channels
    let (work_tx, work_rx) = bounded::<WorkItem>(total_files);
    let (result_tx, mut result_rx) = mpsc::channel::<WorkResult>(total_files);

    // Create progress bars
    let (multi, main_pb, worker_spinners) = create_progress_bars(total_files, num_workers);

    // Spawn workers
    let mut handles = Vec::with_capacity(num_workers);
    for i in 0..num_workers {
        let rx = work_rx.clone();
        let tx = result_tx.clone();
        let spinner = worker_spinners[i].clone();
        let stats_clone = Arc::clone(&stats);

        handles.push(tokio::spawn(async move {
            worker(i, rx, tx, spinner, stats_clone).await;
        }));
    }
    drop(result_tx); // Drop original sender

    // Enqueue work items
    for item in work_items {
        work_tx.send(item).await.context("Failed to enqueue work item")?;
    }
    drop(work_tx); // Signal no more work

    // Collect results
    let mut results = Vec::with_capacity(total_files);
    while let Some(result) = result_rx.recv().await {
        if verbose {
            // Print verbose output
        }
        results.push(result);
        main_pb.inc(1);
    }

    // Wait for workers
    for handle in handles {
        handle.await?;
    }

    main_pb.finish_and_clear();

    Ok((results, stats))
}
```

---

## Error Handling

### Standard Pattern

```rust
use anyhow::{Context, Result};

// In main
#[tokio::main]
async fn main() -> Result<()> {
    let args = Args::parse();

    // Operations with context
    let content = std::fs::read_to_string(&path)
        .with_context(|| format!("Failed to read file: {}", path.display()))?;

    // ...

    Ok(())
}

// In workers - return enum, don't panic
async fn process_item(item: &WorkItem) -> WorkResult {
    match std::fs::read_to_string(&item.input_path) {
        Ok(content) => {
            // Process content...
            WorkResult::Success {
                input: item.input_path.clone(),
                output: item.output_path.clone(),
            }
        }
        Err(e) => {
            WorkResult::Failed {
                input: item.input_path.clone(),
                error: format!("Failed to read: {}", e),
            }
        }
    }
}
```

---

## Styling System

### Standard Styles

```rust
use console::Style;

struct Styles {
    success: Style,
    warning: Style,
    error: Style,
    info: Style,
    header: Style,
    dim: Style,
    worker_styles: Vec<Style>,
}

impl Styles {
    fn new() -> Self {
        Self {
            success: Style::new().green().bold(),
            warning: Style::new().yellow(),
            error: Style::new().red().bold(),
            info: Style::new().cyan(),
            header: Style::new().white().bold(),
            dim: Style::new().dim(),
            worker_styles: vec![
                Style::new().magenta(),
                Style::new().cyan(),
                Style::new().blue(),
                Style::new().green(),
                Style::new().yellow(),
                Style::new().red(),
                Style::new().white(),
                Style::new().magenta().bold(),
            ],
        }
    }

    fn worker_style(&self, id: usize) -> &Style {
        &self.worker_styles[id % self.worker_styles.len()]
    }
}
```

### Standard Symbols

| Symbol | Meaning | Usage |
|--------|---------|-------|
| `✓` | Success | `style("✓").green()` |
| `✗` | Failure | `style("✗").red()` |
| `⚠` | Warning | `style("⚠").yellow()` |

---

## Main Entry Point Structure

### Three-Phase Execution Pattern

```rust
#[tokio::main]
async fn main() -> Result<()> {
    let args = Args::parse();
    let styles = Styles::new();

    // ═══════════════════════════════════════════════════════════════
    // PHASE 1: Configuration Display
    // ═══════════════════════════════════════════════════════════════
    println!("{}", styles.header.apply_to("Tool Name v0.1.0"));
    println!("{}", styles.dim.apply_to("═".repeat(40)));
    println!("Workers:   {}", styles.info.apply_to(args.workers));
    println!("Recursive: {}", styles.info.apply_to(args.recursive));
    if let Some(ref out) = args.output {
        println!("Output:    {}", styles.info.apply_to(out.display()));
    }
    println!();

    let start = std::time::Instant::now();

    // ═══════════════════════════════════════════════════════════════
    // PHASE 2: Discovery
    // ═══════════════════════════════════════════════════════════════
    println!("{} Discovering files...", styles.dim.apply_to("[1/3]"));

    let input_paths: Vec<PathBuf> = args.input.into_iter().flatten().collect();
    let work_items = discover_files(&input_paths, args.recursive, args.output.as_ref())?;

    if work_items.is_empty() {
        println!("  {} No files found to process", styles.warning.apply_to("⚠"));
        return Ok(());
    }

    println!("  Found {} file(s)", styles.success.apply_to(work_items.len()));
    println!();

    // ═══════════════════════════════════════════════════════════════
    // PHASE 3: Processing
    // ═══════════════════════════════════════════════════════════════
    println!("{} Processing files...", styles.dim.apply_to("[2/3]"));

    let (results, stats) = process_files(work_items, args.workers, args.verbose).await?;

    // ═══════════════════════════════════════════════════════════════
    // PHASE 4: Summary
    // ═══════════════════════════════════════════════════════════════
    println!();
    println!("{} Summary", styles.dim.apply_to("[3/3]"));
    println!("{}", styles.dim.apply_to("═".repeat(40)));

    let succeeded = stats.files_succeeded.load(Ordering::Relaxed);
    let skipped = stats.files_skipped.load(Ordering::Relaxed);
    let failed = stats.files_failed.load(Ordering::Relaxed);

    println!("  {} {}", styles.success.apply_to("Succeeded:"), succeeded);
    if skipped > 0 {
        println!("  {} {}", styles.warning.apply_to("Skipped:  "), skipped);
    }
    if failed > 0 {
        println!("  {} {}", styles.error.apply_to("Failed:   "), failed);
    }
    println!("  Time:      {:.2?}", start.elapsed());

    // Exit with error code if failures occurred
    if failed > 0 {
        std::process::exit(1);
    }

    Ok(())
}
```

---

## File Discovery Pattern

```rust
use walkdir::WalkDir;
use std::collections::HashSet;

fn discover_files(
    input_paths: &[PathBuf],
    recursive: bool,
    output_dir: Option<&PathBuf>,
) -> Result<Vec<WorkItem>> {
    let mut work_items = Vec::new();
    let mut seen = HashSet::new();

    for input_path in input_paths {
        if !input_path.exists() {
            eprintln!("{} Path does not exist: {}",
                console::style("Warning:").yellow(),
                input_path.display()
            );
            continue;
        }

        if input_path.is_file() {
            if is_valid_extension(input_path) {
                let canonical = input_path.canonicalize()
                    .unwrap_or_else(|_| input_path.clone());
                if seen.insert(canonical) {
                    let output_path = compute_output_path(input_path, None, output_dir);
                    work_items.push(WorkItem {
                        input_path: input_path.clone(),
                        output_path,
                    });
                }
            }
        } else if input_path.is_dir() {
            let walker = if recursive {
                WalkDir::new(input_path).follow_links(true)
            } else {
                WalkDir::new(input_path).max_depth(1)
            };

            for entry in walker.into_iter().filter_map(|e| e.ok()) {
                let path = entry.path();
                if path.is_file() && is_valid_extension(path) {
                    let canonical = path.canonicalize()
                        .unwrap_or_else(|_| path.to_path_buf());
                    if seen.insert(canonical) {
                        let relative = path.strip_prefix(input_path)
                            .ok().map(|p| p.to_path_buf());
                        let output_path = compute_output_path(path, relative.as_ref(), output_dir);
                        work_items.push(WorkItem {
                            input_path: path.to_path_buf(),
                            output_path,
                        });
                    }
                }
            }
        }
    }

    Ok(work_items)
}

fn is_valid_extension(path: &Path) -> bool {
    path.extension()
        .map_or(false, |ext| ext.eq_ignore_ascii_case("your_extension"))
}

fn compute_output_path(
    input_path: &Path,
    relative_path: Option<&PathBuf>,
    output_dir: Option<&PathBuf>,
) -> PathBuf {
    let output_filename = input_path
        .file_stem()
        .map(|s| format!("{}.out_ext", s.to_string_lossy()))
        .unwrap_or_else(|| "output.out_ext".to_string());

    match output_dir {
        Some(out_dir) => {
            if let Some(rel) = relative_path {
                let rel_parent = rel.parent().unwrap_or(Path::new(""));
                out_dir.join(rel_parent).join(&output_filename)
            } else {
                out_dir.join(&output_filename)
            }
        }
        None => {
            input_path.with_extension("out_ext")
        }
    }
}
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success (all files processed) |
| `1` | Partial failure (some files failed) |

Always use `std::process::exit(1)` when `failed > 0` for proper PowerShell pipeline integration.

---

## PowerShell Integration Notes

1. **Bracket syntax** allows multiple inputs in single argument: `"[file1 file2 dir1]"`
2. **Argument order** is standardized for predictable positional usage
3. **Exit codes** enable `$LASTEXITCODE` checking in PowerShell
4. **Progress to stderr** keeps stdout clean for piping (use `eprintln!` for verbose output)
5. **No interactive prompts** - all inputs via arguments

---

## Checklist for New CLI Tools

- [ ] Uses clap derive with standard argument order
- [ ] Supports bracket input syntax `[item1 item2 ...]`
- [ ] Has `-i`, `-o`, `-r`, `-w`, `-v` flags in correct order
- [ ] Uses tokio + async_channel for parallelism
- [ ] Uses indicatif for progress bars with standard template
- [ ] Uses anyhow for error handling with `.context()`
- [ ] Uses AtomicUsize for thread-safe stats
- [ ] Has three-phase main structure (Config → Process → Summary)
- [ ] Exits with code 1 on any failures
- [ ] Worker count defaults to CPU cores
