# Configuration

UBLX merges **global** config first, then **local** overrides from the indexed directory. Config is optional; unset keys use defaults.

## Config locations

| Scope | macOS / Linux | Windows |
|-------|---------------|---------|
| Global | `~/.config/ublx/ublx.toml` | `%APPDATA%\ublx\ublx.toml` |
| Config cache | `~/.local/share/ublx/configs/` | `%LOCALAPPDATA%\ublx\configs\` |
| Local (per project) | `.ublx.toml` or `ublx.toml` in the indexed directory | same |

Only keys present in each file override defaults. **Global-only** keys cannot be set from local project files.

## Global-only keys

| Key | Type | Description |
|-----|------|-------------|
| `opacity_format` | string (optional) | When `bg_opacity` &lt; 1: `rgba` (default) or `hex8` (`#RRGGBBAA`) for OSC 11 background |
| `[command_mode].leader` | string (optional) | Single letter `a`–`z` for Command Mode (`Ctrl+{letter}`). Default `"a"`. **`j` and `k` are reserved** for jump-by-10 |

Example:

```toml
[command_mode]
leader = "a"
```

Edit from **Settings → Global** as well (Enter cycles; type a letter when the row is focused). Help and the Command Mode popup title show the active leader.

`ask_enhance_on_new_root` is **removed** in 0.4.0. There is no first-run “Enhance all files?” setting.

## Common keys (global and/or local)

| Key | Type | Description |
|-----|------|-------------|
| `theme` | string | Palette display name — see [Themes & palettes](/themes); `ublx --themes` lists values |
| `layout` | table | `left_pct`, `middle_pct`, `right_pct` (0–100, must sum to 100). Default: 10 / 30 / 60 |
| `bg_opacity` | float (optional) | `0.0`–`1.0`; below `1.0` uses terminal default fill so wallpaper can show through |
| `show_hidden_files` | bool | Include dotfiles in the index |
| `hash` | bool | Compute blake3 per file (slower; needed for duplicates and change detection) |
| `follow_links` | bool | Follow directory symlinks while walking (**v0.3.1+**; default `false`). Directory symlinks are still listed when off; the root path is always canonicalized on open. Takes effect on the **next snapshot** (same as `hash` / `show_hidden_files`) |
| `exclude` | array of strings | Extra path patterns to exclude (**startup only**, not hot-reloadable). **Appended** after the built-in default excludes |
| `editor_path` | string | Editor for “Open (Terminal)”; falls back to `$EDITOR` |
| `run_snapshot_on_startup` | bool (optional) | Default `true`: background snapshot on TUI open and root switch. `false` keeps existing DB until you snapshot |
| `typed_column_tables` | string (optional) | Metadata/Writing column stats: `none`, `abbrev` (default), or `full`. Alias: `column_stats` |

All keys except `exclude` are **hot-reloadable** when saved in a loaded config file (`follow_links`, `hash`, and `show_hidden_files` apply on the **next snapshot**). A file watcher debounces reloads from global and local paths; invalid TOML keeps the last good cached overlay.

`enable_enhance_all` is **removed** in 0.4.0. Snapshot auto-Zahir uses the built-in kind/size rule below. Manual **Enhance** is an update action in the TUI / web UI, not a setting.

## Default snapshot excludes

Built-in skip names and globs live in the binary. Nefaxer matches each pattern against path segments, so `target` drops that directory and everything under it, `.git` drops the whole git tree, and `.github` is a different segment and stays indexable. `.env.*` is a Nefaxer glob (`*` / `?`).

| Kind | Patterns |
| ---- | -------- |
| Artifacts | `target`, `node_modules`, `dist`, `build`, `out`, `object`, `.venv`, `venv`, `__pycache__`, `.mypy_cache`, `.ruff_cache`, `.pytest_cache`, `.next`, `coverage` |
| Likely secrets | `.env`, `.env.*` |
| VCS | `.git` |

Keep `.github`. Implicit names also skipped: `.nefaxer`, `ublx.toml`, `.ublx.toml`, `ublx-export`.

User `exclude` still **appends**. Defaults are **not** copied into `.ublx.toml` / `ublx.toml`.

## Zahir run rule

Snapshot writes the path catalog first and makes it readable immediately. Auto-Zahir continues and patches rows.

Always auto-run when non-empty: Image, Video, Audio, Csv, Json, Parquet, ArrowIpc, Avro, Orc, Sqlite, Npy, Npz, Hdf5, NetCdf, Mtx, Mat, Zarr, Tetration, Pickle, Pdf, Docx, Xlsx, Pptx, Epub, Html, Onnx, Gguf, Tflite, Safetensors, Zip, Archive, Toml, Yaml, Xml, Ini.

Auto-run when size ≥ 4 KiB: Code, Text, Markdown, Log.

Never auto-run: Unknown. Empty files and ordinary directories are skipped (Zarr store roots are the directory exception).

Budget: **10,000** auto-Zahir files or **2 GiB** of those file sizes, whichever first. Hitting the budget stops new auto-Zahir, finishes in-flight work, and leaves remaining eligible files path-only. Snapshot still succeeds.

Later snapshot keeps existing Zahir JSON, does not recharge budget for unchanged enriched files, and spends remaining budget on files that still need Zahir.

Manual **Enhance** still works, including while background Zahir is running.

## Subtree skip (`[[enhance_policy]]`)

Optional `[[enhance_policy]]` rows may **skip** auto-Zahir for a path prefix (`manual`). They do not replace the built-in kind/size table. `auto` still uses that table.

| Field | Values |
|-------|--------|
| `path` | Prefix relative to the indexed directory (`/` separators) |
| `policy` | `manual` — skip auto-Zahir under this prefix; `auto` — leave the built-in rule in charge |

The **longest matching** `path` wins.

```toml
[[enhance_policy]]
path = "vendor"
policy = "manual"
```

Force-migrate of a pre-0.4.0 toml **drops** `[[enhance_policy]]`. Re-add a `manual` row after migrate if you still want a subtree skip. TUI / web **Space** → **p** on a directory can write a new row.

See [Enhance policies](/guides/enhance-policies).

## Force-migrate (pre-0.4.0) {#force-migrate-pre-040}

Pre-0.4.0 catalogs and configs are not kept readable. The first 0.4.0 open **force-migrates**. There is no old-format reader.

**DB:** detect a missing or non-`0.4.0` catalog version, rewrite the ubli in place, resnapshot under current excludes + the Zahir run rule, keep lenses, and drop lens paths that no longer exist after excludes.

**TOML:** rewrite global, local, and last-applied `ublx.toml` / `.ublx.toml`:

- Drop `enable_enhance_all`, `ask_enhance_on_new_root`, `[[enhance_policy]]`
- Keep theme, layout, hash, hidden files, user `exclude`, and other still-valid keys
- Do **not** copy built-in excludes into the file

`query` / `doctor` / `serve` refuse a pre-0.4.0 DB until migration + snapshot finish. Run `ublx` or `ublx --snapshot-only` in that directory. Old binaries are not supported after 0.4.0.

## CLI flags (config-related)

Headless flags that write or seed local config:

```text
ublx --snapshot-only <DIR>     # headless index; writes local config if missing
ublx --export <DIR>            # flat Zahir JSON under ublx-export/
```

Full synopsis, examples, and `--themes` / `--dev`: [CLI](/cli). First-run walkthrough: [Install](/getting-started).
