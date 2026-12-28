# BloodCode — Technical Experiment Report

## 1. Objective

Evaluate whether [Blood](https://github.com/anomalyco/blood) and its native `pkg/ui` library can serve as the foundation for a VS Code–inspired desktop code editor (architecturally inspired by [RSCode](https://github.com/rokartur/rscode)), without Electron, React, DOM, or WebView.

## 2. Target Toolchain & API Verification

- **Pinned Blood version:** `v0.0.25` (latest stable release at time of investigation).
- **Authoritative API source:** Full local clone of `anomalyco/blood` (7,782 files) used strictly to verify real signatures before writing code.
- **Verified `std.sys` APIs:**
  - `std.sys.command(name: str) -> std.sys.Command`
  - `std.sys.Process.run_status(cmd) -> std.sys.Output` (requires `std.sys.SystemProcess`)
  - `std.sys.Output { status: std.sys.Exit, stdout: str, stderr: str }` (`Exit.Code { code: i32 }` / `Exit.Unknown`)
  - `std.sys.Fs.list(dir: str) -> Vec<std.sys.DirEntry> fails { IoError }` (requires `std.sys.SystemFs`)
  - `std.sys.DirEntry { name: str, kind: std.sys.FileKind, hidden: bool }` (no `.path` field; reconstructed via `std.path.join`)
- **Verified `pkg/ui` APIs:**
  - `ui.run(title, w, h, init, draw, on) -> u8 needs { ui.WindowHost }`
  - `ui.SharedDocument.new(id, text, limit, cap)` and `.mount(key, window) -> Option<Owner>`
  - `v.editor`, `v.col`, `v.row`, `v.scroll`, `v.text`, `v.button`, `v.on_click`
  - `ui.kit.tabs`, `ui.Theme`, `ui.Style`, `ui.Font`, `ui.Box`, `ui.Insets`, `ui.Color`
- **Verified official libraries declared in `package.blood`:** `ui` (`allow_ffi = true`), `syntax`, `jsonrpc`, `terminal`, `vt`, `fuzzy`, `regex`.
- **Verified Blood syntax constraints:**
  - No `import` statements; dependencies resolve by package name from `package.blood`.
  - No `while` keyword; loops use `loop { if cond { break } ... }`.
  - No `to_lower()` / `to_upper()` on `str`; ASCII case folding implemented explicitly via `lower_byte`.

## 3. Architecture Implemented

```text
bloodcode/
  model.blood         # Shared types, OpenTab, TreeNode, path & language helpers
  theme.blood         # Dark+ inspired palette (Pal) + ui.Theme conversion
  fs.blood            # std.sys.Fs wrappers, sorting, ignore list, bounded walk
  explorer.blood      # Lazy workspace tree model + rendering
  editor.blood        # Tab strip + ui.SharedDocument / v.editor integration
  search.blood        # pkg/fuzzy file ranking + text search in file/workspace
  git.blood           # External git CLI integration via std.sys.Process
  lsp.blood           # LSP config, diagnostics model, JSON-RPC 2.0 payloads
  terminal.blood      # One-shot sh -c command execution + output log panel
  main.blood          # AppState, Msg, update, workbench draw, main()
  model_tests.blood   # Unit tests for model helpers
  search_tests.blood  # Unit tests for search, git porcelain, LSP JSON
```

## 4. Feature Status

### Implemented (source complete against verified v0.0.25 APIs)
- Workbench layout: title bar, activity bar, primary side panel, central editor area, optional bottom panel, status bar.
- Dark theme palette (`Pal.dark()`).
- Explorer panel with lazy directory loading, sorting (directories first, case-insensitive), and hidden-file filtering.
- Multi-tab editor bar (`ui.kit.tabs`) and `ui.editor` mounting with `ui.SharedDocument`.
- File open/switch/close lifecycle and language detection (17 languages).
- Workspace text search (case-insensitive, bounded by `max_files` and `max_hits`) and `fuzzy.Matcher` file ranking helper.
- Git integration via external `git` CLI (`status --porcelain`, branch detection, stage, unified diff), gracefully handling missing `git` or non-repo directories.
- Unit test suites (`model_tests.blood`, `search_tests.blood`).

### Partially Implemented
- **Save / Save As:** Writes the app-side `buffer` snapshot to disk. Live edits inside `ui.editor` cannot yet be read back due to `SharedDocument.doc` being private in Blood v0.0.25.
- **LSP:** Models server config, diagnostics, and `initialize`/`shutdown` JSON-RPC payloads. Persistent bidirectional stdio streaming to a child LSP server is not yet wired.
- **Terminal:** Executes explicit commands via `sh -c` and displays stdout/stderr. A persistent interactive PTY-backed shell is not yet implemented.

### Not Implemented
- Live `pkg/syntax` per-token highlighting inside `ui.editor`.
- Full keyboard shortcut dispatcher (`Ctrl+O`, `Ctrl+S`, `Ctrl+P`, `Ctrl+F`, `Ctrl+W`, `Ctrl+Tab`).
- File create/rename/delete dialogs with confirmation in the Explorer.
- Benchmarks (blocked by inability to compile/run in this sandbox).

## 5. Build, Test, and Environment Blockers

**Neither compilation, tests, nor UI execution could be performed in this sandbox:**

1. **Toolchain download blocked:** `release-assets.githubusercontent.com` resets/EOFs TLS connections from both `curl` and `gh`, so the Blood `v0.0.25` tarball could not be fetched.
2. **No bootstrap compiler / package manager:** No `stage0` compiler exists in the Blood repository, `apt-get` is permission-denied, and no container runtime (`docker`/`podman`) is available.
3. **Headless / no GPU:** Even with a compiled binary, `pkg/ui` requires Vulkan/wgpu and a Wayland/X11 display server; `ui.run` returns exit code `2` when a window cannot be opened.

No fake build logs, test outputs, or benchmark numbers are reported.

## 6. Key Upstream Limitation Discovered

**`ui.SharedDocument` opacity (Blood v0.0.25):**
`SharedDocument` stores its `ui.doc.Document` in a private field and exposes only `.new`, `.mount`, `.session`, `.pane_live`, and `.position`. Neither `SharedDocument` nor `v.editor` / `v.editor_in` provides a public text getter or a change callback (unlike `v.text_field`). Until upstream `pkg/ui` exposes read access to the edited document or an edit event, full save-of-live-edits in a `pkg/ui` editor requires either upstream changes or maintaining a separate editable text model.

## 7. Recommended Next Steps

1. Compile and run `blood test` / `blood build` / `blood run` on a Linux x86-64 machine with Blood `v0.0.25` and Vulkan/Wayland/X11, fixing any minor type-checker diagnostics.
2. Expose a public read API or change callback on `ui.SharedDocument` / `v.editor` (or wrap `ui.doc.Document`) to complete live-edit saving and dirty tracking.
3. Add persistent child-process stdio piping for `pkg/jsonrpc` (LSP) and PTY integration with `pkg/terminal` + `pkg/vt`.
4. Wire `pkg/syntax` highlighting and keyboard shortcuts (`Ctrl+S`, `Ctrl+P`, `Ctrl+F`, `Ctrl+W`).
5. Record reproducible startup, memory, file-open, and search benchmarks.
