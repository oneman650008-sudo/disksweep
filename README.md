# DiskSweep

Fast, transparent disk cleanup and storage analysis desktop application built with **Rust**, **Tauri v2**, **React**, and **Tailwind CSS**.

## Features

- **Drive Overview**: Inspect all mounted drives with used/free/total capacity, color-coded health bars (green < 70%, amber < 90%, red >= 90%), auto-refresh, and last-scanned timestamps.
- **Streaming Directory Size Map**: Squarified interactive treemap with drill-down breadcrumbs, live incremental streaming updates during scans, files/sec + ETA telemetry, and instant `Esc` cancellation.
- **Smart Safe-to-Delete Recommendations**: Deterministic rules engine categorizing items as **Safe**, **Review**, or **Danger** with plain-English explanations. Dangerous system/user paths are hidden by default.
- **Safe Cleanup Execution**: Defaults to recoverable **Move to Recycle Bin**; **Delete permanently** requires typing `DELETE`. Includes per-session cleanup log with undo and a clear summary dialog.
- **Large Files Finder**: Top-N largest files filterable by size, age, and type, with a **Group by Extension** view.
- **Duplicate File Finder**: Two-pass detector (exact byte size grouping -> parallel **BLAKE3** hashing) with side-by-side comparison and smart copy-preservation selection.
- **Scheduled Cleanup**: Lightweight recurring cleanup profiles that can run on demand or on a schedule.
- **Keyboard First & Accessible**: `Ctrl+K` command palette, `Ctrl+F` search focus, `Esc` scan cancellation, dark mode by default with persistent light mode toggle.

## Architecture

```text
src-tauri/
  Cargo.toml         # Rust dependencies (tauri v2, tokio, sysinfo, walkdir, blake3, trash, windows)
  tauri.conf.json    # Tauri v2 window + build configuration
  src/
    main.rs          # Tauri setup + IPC command registration
    models.rs        # Shared serde types (DriveInfo, DirNode, Suggestion, SafetyLevel, ...)
    sys.rs           # sysinfo drive enumeration + Windows Recycle Bin COM helpers
    scan.rs          # tokio + walkdir streaming scanner emitting scan_progress / scan_done
    analyze.rs       # Priority-ordered rules engine (Danger > Safe > Review)
    cleanup.rs       # Per-item transactional Recycle Bin + permanent delete with progress events
    duplicates.rs    # Two-pass size grouping + rayon/BLAKE3 parallel hashing
    scheduler.rs     # Recurring cleanup profile state
src/
  pages/             # Overview, Map, Clean, LargeFiles, Duplicates, Settings
  components/        # SizeBar, Treemap, SafetyBadge, ConfirmDialog, CommandPalette, ...
  lib/               # Tauri IPC bridge, pure rules engine, treemap layout, formatters
docs/
  SAFETY_RULES.md    # How the safety rules work
```

## Build & Run

### Web Preview
```bash
npm install
npm run dev
```

### Unit Tests
```bash
npx --yes tsx --test src/lib/core.test.ts
```

### Desktop Binary (Rust + Tauri v2)
Requires Rust toolchain (`1.77+`) and Tauri v2 prerequisites:
```bash
npm install
cargo tauri dev      # Development desktop window
cargo tauri build    # Production installer (~10 MB binary)
```

For full details on how items are categorized, see [docs/SAFETY_RULES.md](docs/SAFETY_RULES.md).
