# BLOODCODE

Experimental VS Code–inspired code editor implemented natively in [Blood](https://github.com/anomalyco/blood) using `pkg/ui`, without Electron, React, DOM, or WebView.

> **Status:** Experimental source implementation targeting Blood **v0.0.25** (pinned). Because the Blood release CDN (`release-assets.githubusercontent.com`) was TLS-blocked in the development sandbox and the sandbox is headless with no GPU, the code could **not** be compiled or rendered in that environment. See [`docs/EXPERIMENT_REPORT.md`](docs/EXPERIMENT_REPORT.md) for the full, honest report.

## Architecture

All code lives in `bloodcode/`:

| Module | Responsibility |
| --- | --- |
| `model.blood` | Shared enums (`Activity`, `Panel`, `StatusKind`, `Focus`, `Lang`), `OpenTab`, `TreeNode`, pure path/language helpers |
| `theme.blood` | Dark palette (`Pal.dark()`) and conversion to `ui.Theme` |
| `fs.blood` | Real `std.sys.Fs` wrappers, sorting, ignore rules, bounded recursive file collection |
| `explorer.blood` | Lazily-expanded workspace file tree model and rendering |
| `editor.blood` | Tab bar, `ui.SharedDocument` / `v.editor` mounting, open/save/save-as/close |
| `search.blood` | Fuzzy file ranking (`pkg/fuzzy`) and case-insensitive in-file / workspace text search |
| `git.blood` | External `git` CLI integration via `std.sys.Process.run_status` (`status --porcelain`, branch, stage, diff) |
| `lsp.blood` | LSP configuration, diagnostics model, JSON-RPC 2.0 `initialize`/`shutdown` payload builders (`pkg/jsonrpc`) |
| `terminal.blood` | Bottom terminal panel running explicit shell commands via `sh -c` and displaying stdout/stderr |
| `main.blood` | `AppState`, `Msg`, `update`, workbench `draw`, and `main()` calling `ui.run` |
| `model_tests.blood` | Unit tests for path, language, hidden-file, and `eqi` helpers |
| `search_tests.blood` | Unit tests for text search, porcelain parsing, and LSP JSON payloads |

## Requirements (for building & running on a real machine)

- Blood compiler **v0.0.25** (`blood toolchain install 0.0.25`)
- Linux x86-64 (glibc 2.27+) with Clang 16+/19+, Vulkan, wgpu-native, Wayland/XCB, xkbcommon, FreeType, HarfBuzz, Fontconfig (required by `pkg/ui`)
- Optional: `git` in `PATH` for Source Control panel

## Build, test, and run

```bash
blood pkg check
blood test
blood build
blood run
```

## Known limitations

1. **Save & `SharedDocument` opacity (Blood v0.0.25):** `ui.SharedDocument.doc` is private with no public text getter, and `v.editor` has no change callback. Opening populates both `SharedDocument` and an app-side `buffer` snapshot; saving writes `buffer` to disk.
2. **LSP streaming:** `std.sys.Process` is used for one-shot commands; bidirectional stdio streaming to a persistent LSP child process is not wired yet.
3. **Interactive PTY terminal:** Commands run one-shot via `sh -c` rather than through a persistent PTY-backed shell.
4. **Syntax highlighting & keyboard shortcuts:** Language detection is wired to the status bar; per-token `pkg/syntax` highlighting and full shortcut bindings are follow-up work.
5. **Uncompiled in sandbox:** See `docs/EXPERIMENT_REPORT.md` for environment blockers.

## License

MIT — see [`LICENSE`](LICENSE).
