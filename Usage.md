# Usage Guide

This guide covers how to use CLI applications built from the Rust CLI Template.

## Input Syntax

### Single File
```powershell
tool -i "C:\path\to\file.ext"
```

### Single Directory
```powershell
tool -i "C:\path\to\directory"
```

### Multiple Items (Bracket Syntax)
```powershell
tool -i "[file1.ext file2.ext C:\directory]"
```

The bracket syntax allows specifying multiple files and directories in a single argument, separated by spaces.

## Common Options

### Output Directory (`-o, --output`)

Redirect all output to a specific directory:

```powershell
tool -i "[input1 input2]" -o "C:\output"
```

Without `-o`, output files are created alongside input files.

### Recursive Mode (`-r, --recursive`)

Process directories recursively:

```powershell
tool -i "C:\project" -r
```

Without `-r`, only immediate children of directories are processed.

### Worker Count (`-w, --workers`)

Control parallel processing:

```powershell
# Use 4 workers
tool -i "[files...]" -w 4

# Default: uses all CPU cores
tool -i "[files...]"
```

### Verbose Mode (`-v, --verbose`)

Enable detailed output:

```powershell
tool -i "[files...]" -v
```

Shows per-file status and any warnings encountered.

## PowerShell Integration

### Checking Exit Codes

```powershell
tool -i "[files...]"
if ($LASTEXITCODE -ne 0) {
    Write-Error "Processing failed"
    exit 1
}
```

### Pipeline Usage

```powershell
# Process files from a list
Get-Content files.txt | ForEach-Object { tool -i $_ }

# Conditional processing
tool -i "[files...]" && Write-Host "Success" || Write-Error "Failed"
```

### Batch Processing

```powershell
# Process multiple directories
$dirs = @("C:\project1", "C:\project2", "C:\project3")
$input = "[" + ($dirs -join " ") + "]"
tool -i $input -r -w 8
```

## Progress Display

During execution, you'll see:

```
Tool Name v0.1.0
========================================
Workers:   8
Recursive: true
Output:    C:\output

[1/3] Discovering files...
  Found 42 file(s)

[2/3] Processing files...
  [spinner] [00:00:05] [████████████░░░░░░░░░░░░░░░░] 25/42 (3s)
  [spinner] Worker 0: document.html
  [spinner] Worker 1: report.html
  [spinner] Worker 2: idle

[3/3] Summary
========================================
  Succeeded: 40
  Skipped:   1
  Failed:    1
  Time:      5.23s
```

## Exit Codes

| Code | Meaning | Action |
|------|---------|--------|
| `0` | All files processed successfully | Continue pipeline |
| `1` | One or more files failed | Check verbose output |

## Troubleshooting

### "Path does not exist"

The input path wasn't found. Check:
- Path spelling
- Quotes around paths with spaces
- Drive letter accessibility

### "No files found to process"

No matching files in the input. Check:
- File extension filter
- `-r` flag for nested directories
- Bracket syntax formatting

### "Failed to create output directory"

Permission issue. Check:
- Write permissions on output path
- Disk space availability
- Path length limits on Windows

### Progress bar not updating

This is normal for very fast operations. The bar updates every 100ms.
