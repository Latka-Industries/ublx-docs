# Install

UBLX is a **catalog**, not a file manager. It turns **one folder into one ubli** you browse in the terminal. Indexing is powered by [Nefaxer](/nefaxer/); deep metadata comes from [ZahirScan](/zahirscan/) during snapshot auto-Zahir and manual Enhance. Headless `query` / `doctor` / `roots` ship by default; optional `serve` exposes an HTTP API, and `ui` embeds a browser SPA.

::: warning Development status
UBLX is in active development — expect breaking changes. See the [UBLX repo](https://github.com/Latka-Industries/UBLX) for the latest.
:::

This page documents the **0.4.0** install contract.

## Prerequisites

- A terminal with **truecolor** (24-bit) and image support
- A [**Nerd Font**](https://github.com/ryanoasis/nerd-fonts) is strongly recommended

**Optional tools** (improve previews):

| Tool | Role |
|------|------|
| `tree` | Directory preview in the Viewer |
| `pdftoppm` or `mutool` | PDF page raster preview |
| `ffmpeg` | Video frame preview |
| `resvg` | SVG raster preview (same backend as Yazi) |
| `netcdf` / `libnetcdf` | Linked by default; build without: `cargo build --no-default-features` |

## Install UBLX

Users install **`ublx`**. Every `ublx-*` crate is published so `ublx` can resolve from crates.io, including **`ublx-web`**. Linked versions: `ublx` and every `ublx-*` crate share the workspace version (**`0.4.0` at this release**). Those crates are not a second product install path.

### Homebrew

```bash
brew tap Latka-Industries/ublx https://github.com/Latka-Industries/UBLX
brew install Latka-Industries/ublx/ublx
```

Homebrew builds with the embedded serve UI (`--features ui`) — TUI-shaped browser at `ublx serve --open`.

### Cargo

```bash
cargo install ublx                     # TUI + query/doctor/roots (default)
cargo install ublx --features serve    # + `ublx serve` HTTP API
cargo install ublx --features ui       # + serve + embedded Leptos SPA
cargo install ublx --no-default-features --features serve   # serve/query without TUI
```

Default crates.io install is **TUI + catalog CLI**. `serve` / `ui` are opt-in; `ui` implies `serve`. `cargo install ublx --features ui` still embeds `assets/web-ui/` from the `ublx` tarball.

`ublx-web` on crates.io is the published WASM UI **source**. `ublx` does **not** Cargo-depend on it (`cargo install` cannot build the SPA). Git / source builds remain valid.

Or build from source:

```bash
git clone https://github.com/Latka-Industries/UBLX.git
cd UBLX
./crates/ublx-web/build.sh          # WASM + Tailwind → assets/web-ui/
cargo install --path . --features ui
```

## First run

Open the TUI on a project directory:

```bash
ublx /path/to/your/project
```

UBLX indexes the tree, stores a per-root SQLite snapshot (ubli) under your user cache (`ubli/`), and opens the catalog. Snapshot writes the path catalog, then auto-runs ZahirScan by the built-in kind/size rule. Manual **Enhance with ZahirScan** still updates a file when you need depth on a path-only row.

If the catalog is from before 0.4.0, the first 0.4.0 open force-migrates it. `query` / `doctor` / `serve` refuse the old DB until that snapshot finishes. See [Configuration](/configuration#force-migrate-pre-040).

Headless index/export (`--snapshot-only`, `--children`, `--export`) and catalog tools (`ublx query`, `ublx doctor`, `ublx roots`, optional `ublx serve` / `--url` / `UBLX_URL`): [CLI](/cli).

Agent loop:

```text
ublx roots --json
ublx doctor DIR --json
ublx --snapshot-only DIR     # if stale
ublx query DIR --json
```

## What you get on day one

| Step | Result |
|------|--------|
| First `ublx <dir>` | Snapshot + TUI on **Snapshot** tab; one folder → one ubli |
| Snapshot | Path catalog first, then auto-Zahir (kind/size + budget) |
| Optional Enhance | Per-file update via ZahirScan |
| Later runs | Fast **Delta** tab vs previous snapshot |

## Next steps

- [CLI](/cli) — `ublx --help`, batch snapshot, `query` / `doctor` / `roots` / `serve`, remote `--url`
- [Configuration](/configuration) — default excludes, Zahir run rule, themes, cache paths, force-migrate
- [TUI & modes](/tui/) — Snapshot, Lenses, Delta, panes, keybindings
- [ZahirScan](/zahirscan/) — metadata extraction and export
- [Nefaxer](/nefaxer/) — install, CLI, architecture, UBLX integration
- [Guides](/guides/) — snapshot & browse, previews, change & duplicates, project trees
