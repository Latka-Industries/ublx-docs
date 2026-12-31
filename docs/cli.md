# CLI

```bash
ublx --help
```

```
UBLX is a TUI to index once, enrich with metadata, and browse a flat snapshot in a 3-pane layout with multiple modes.

Usage: ublx [OPTIONS] [DIR]... [COMMAND]

Commands:
  query   Query the `.ublx` catalog (list / detail / delta / lenses)
  doctor  Diagnose `.ublx` DB / path / schema
  roots   List indexed roots with snapshot time, row count, and Zahir presence
  serve   Local HTTP API over the `.ublx` catalog (panza; `--features serve` or `ui`)
  help    Print this message or the help of the given subcommand(s)

Arguments:
  [DIR]...  Directory to index (when no subcommand). Repeat DIR with `--snapshot-only` to snapshot several roots

Options:
      --children <DIR>  With `--snapshot-only`, snapshot each immediate subdirectory of DIR as its own catalog. Skips hidden names and built-in snapshot artifact names. Does not snapshot DIR itself
  -s, --snapshot-only   Headless snapshot. Writes the path catalog, then auto-Zahir using the built-in run rule. Writes a local config file when this dir has none. Pass several DIRs, or `--children DIR`, to snapshot many roots in one run
  -x, --export          Headless: write each Zahir JSON to `ublx-export/` as flat `{path}.json` files
      --dev             Dev mode: tui-logger drain + `move_events` + trace-level default filter
      --themes          Print available themes grouped by appearance
  -h, --help            Print help
  -V, --version         Print version
```

Default crates.io `ublx --help` omits `serve` until the binary is built with `--features serve` or `ui` (Homebrew uses `ui`).

UBLX is a **catalog**, not a file manager. **One folder → one ubli** (per-root SQLite under your user `ubli` cache). Nested catalogs stay distinct.

## Synopsis

| Invocation | Behavior |
|------------|----------|
| `ublx [DIR]` | Index (if needed), open the **TUI** on the catalog for `DIR` (default `.`) |
| `ublx -s [DIR]` | **Headless** snapshot — path catalog, then auto-Zahir by the built-in run rule |
| `ublx -s DIR [DIR…]` | Headless snapshot of **several** roots; each `DIR` is its own catalog |
| `ublx -s --children DIR` | Headless snapshot of each **immediate** subdirectory of `DIR` (not `DIR` itself) |
| `ublx -x [DIR]` | Headless **export** of Zahir JSON to `ublx-export/` (one catalog) |
| `ublx query [DIR]` | Read the catalog (list / filter / detail) without the TUI |
| `ublx doctor [DIR]` | Diagnose catalog path, schema, integrity, freshness |
| `ublx roots` | List indexed roots with last snapshot, row count, and `has_zahir` |
| `ublx serve [DIR]` | Local **HTTP API** over the catalog (default `127.0.0.1:8787`); requires `--features serve` (or `ui`). With `ui`, also the embedded browser UI |
| `ublx --themes` | List theme names (light/dark groups) and exit |
| `ublx --dev [DIR]` | TUI with dev logging (`tui-logger`, trace filter) |

TUI keybindings, panes, and tabs are documented in [TUI & modes](/tui/) — not repeated here.

`--enhance-all` and `--full-snapshot` are gone in 0.4.0. Snapshot auto-Zahir follows the built-in kind/size rule. Manual **Enhance** still updates a file after snapshot.

## Arguments

| Argument | Description |
|----------|-------------|
| `DIR` | Project directory to index and browse. Default: current directory (`.`). Repeat with `--snapshot-only` to snapshot several roots. |

UBLX stores a per-root SQLite catalog under your user cache (`ubli/`). Local config: `.ublx.toml` or `ublx.toml` in `DIR`. See [Configuration](/configuration).

With a **subcommand**, pass `DIR` after the subcommand (`ublx query /path/to/project`), not before it.

## Options

### Headless indexing

| Flag | Short | Description |
|------|-------|-------------|
| `--snapshot-only` | `-s` | Index without opening the TUI. Writes the path catalog first, then auto-Zahir. If `DIR` has no local config yet, UBLX **writes** a new one. |
| `--children DIR` | | With `--snapshot-only`, snapshot each immediate subdirectory of `DIR` as its own catalog. Skips hidden names (leading `.`) and built-in snapshot artifact / default-exclude names. Does **not** snapshot `DIR`. Does not require `.git`. Grandchildren are not separate roots. |
| `--export` | `-x` | Write each Zahir JSON under `ublx-export/` as flat `{path}.json` files. One catalog only. |

Fail closed:

- `--children` requires `--snapshot-only`
- `--children` cannot be combined with extra `DIR` arguments
- multiple `DIR` arguments require `--snapshot-only`
- `--export` applies to one catalog
- TUI and web UI open one catalog at a time

A failed root does not stop the rest of the batch. The process exits non-zero if any root failed. A later overlapping nested `DIR` refreshes that nested catalog; it does not merge rows into the parent.

```bash
ublx --snapshot-only /path/to/project
ublx --snapshot-only /path/to/a /path/to/b
ublx --snapshot-only --children /path/to/monorepo
ublx --snapshot-only --export /path/to/project
```

Pre-0.4.0 catalogs: the first 0.4.0 `ublx` or `ublx --snapshot-only` **force-migrates** the ubli and resnapshots. See [Configuration](/configuration#force-migrate-pre-040).

### Other flags

| Flag | Description |
|------|-------------|
| `--dev` | Development mode: `tui-logger` drain, `move_events`, trace-level default filter. |
| `--themes` | Print available palette names grouped by appearance; then exit. Same names as `theme = "..."` in config — see [Themes](/themes). |
| `--help` | Print help. |
| `--version` | Print version. |

## Agent loop

```text
ublx roots --json
ublx doctor DIR --json
ublx --snapshot-only DIR     # if last_snapshot_ns is stale or tree_newer_than_db is true
ublx query DIR --json
```

`query` and `doctor` fail closed when the catalog is missing. After a pre-0.4.0 DB is found they also fail closed until migrate + snapshot finish.

## Subcommands

Catalog tools. `query` / `doctor` **do not** create the DB — run `ublx` or `ublx -s` in `DIR` first (or `POST /snapshot` once serve is up). `serve` is only present when the binary was built with `--features serve` or `ui`. See `ublx query --help` / `ublx doctor --help` / `ublx roots --help` / `ublx serve --help` for the full flag list.

CLI `--json` is UTF-8, pretty-printed. Every agent object includes **`schema_version`: `1`**. Field names are snake_case. Adding a field is allowed; renaming or removing a locked field requires a `schema_version` bump. Human tables stay the default.

### `ublx query`

List or inspect snapshot rows (and related tables) without the TUI. Useful for agents and scripts (`--json`).

| Mode / flag | Behavior |
|-------------|----------|
| _(default)_ | List entries: category, size, zahir, path |
| `--category <NAME>` | Exact category filter (case-sensitive, e.g. `Code`) |
| `--min-size` / `--max-size` | Size filters (bytes) |
| `--contains <STR>` | Path substring filter |
| `--path <REL>` | One row by exact relative path |
| `--zahir` | With `--path`, include nested Zahir JSON |
| `--categories` | List distinct categories |
| `--lenses` / `--lens <NAME>` | List lens names, or paths in a lens |
| `--delta` / `--delta-type` | List `delta_log` (`added` / `mod` / `removed`; `modified` accepted as alias for `mod`) |
| `--limit` / `--offset` | SQL window; `--json` includes `total`, `offset`, `limit`, `entries` |
| `--json` | Machine-readable JSON with `schema_version` |
| `--url <BASE>` | Talk to a running `ublx serve` instead of local `DIR` (also env `UBLX_URL`) |

List rows: `path`, `category`, `size`, `has_zahir`. Detail (`--path`) may add `mtime_ns` and, with `--zahir`, nested `zahir`. Query `--json` also reports `last_snapshot_ns` and `tree_newer_than_db`.

```bash
ublx query --categories --json
ublx query --category Code --json
ublx query --contains main.rs --json
ublx query --path src/main.rs --zahir --json
ublx query --delta --delta-type added --json
```

0.4.0 list JSON:

```json
{
  "schema_version": 1,
  "last_snapshot_ns": 0,
  "tree_newer_than_db": false,
  "entries": [{ "path": "src/main.rs", "category": "Code", "size": 123, "has_zahir": true }]
}
```

Local `query --json` and remote `query --url --json` emit the same agent contract. Serve `GET /entries` may keep SPA shapes (bare array without `limit`).

### `ublx doctor`

Diagnose the expected `.ublx` path, sidecars (`tmp` / `wal` / `shm`), schema, stats, and `PRAGMA quick_check`. Prints PASS / WARN / FAIL; exits non-zero on FAIL. Human output also prints last snapshot time and whether the tree looks newer than the DB.

| Flag | Behavior |
|------|----------|
| `--json` | Emit the full report as JSON (`schema_version`, `last_snapshot_ns`, `tree_newer_than_db`) |
| `--fix` | Remove leftover **tmp / wal / shm** aux files (not the main `.ublx` DB) |
| `--force` | Run even if a snapshot appears in progress (`.ublx_tmp` + tmp wal/shm) |
| `--url <BASE>` | `GET /doctor` on a running serve (also `UBLX_URL`); `--fix` / `--force` are local-only |

Doctor is **blocked** while a snapshot looks active unless you pass `--force`. Do not `--fix` during a live snapshot write. The `zahir` check reports running or partial until the auto-Zahir queue drains or the budget is spent (`warn`).

```bash
ublx doctor .
ublx doctor --json .
ublx doctor --fix .
```

### `ublx roots`

List indexed roots (same recents + DB source as TUI switch / `GET /roots`).

| Flag | Behavior |
|------|----------|
| `--json` | `{ schema_version, roots: [{ path, last_snapshot_ns, snapshot_rows, has_zahir }] }` |
| `--url <BASE>` | `GET /roots` on a running serve; remote rows also include `current` |

```bash
ublx roots
ublx roots --json
```

### Remote client (`--url` / `UBLX_URL`)

`query`, `doctor`, and `roots` can use the same flags against a running [`ublx serve`](#ublx-serve) over HTTP(S). Local `DIR` is ignored when a URL is set. Typical setup: serve on a remote host, SSH tunnel to loopback, **or** point `--url` at an `https://` endpoint.

```bash
ublx serve /path/to/project --port 8787

ssh -N -L 8787:127.0.0.1:8787 user@host

export UBLX_URL=http://127.0.0.1:8787
ublx query --contains src --json
ublx query --path README.md --zahir
ublx doctor --json
ublx roots --json
```

`--json` on the CLI still wraps the agent contract (`schema_version`).

### `ublx serve`

Local HTTP API over the current catalog (bind/health via [panza](https://crates.io/crates/panza)). Default listen: `http://127.0.0.1:8787`.

**Build features:** `serve` is opt-in (`cargo install ublx --features serve`). **`--features ui`** (Homebrew default) implies `serve` and embeds a Leptos SPA — same chrome/modes as the TUI. `--features ui` still embeds `assets/web-ui/` from the `ublx` tarball. With `serve` but without `ui`, `GET /` is **404** and only JSON routes respond. Dev loop: `UBLX_WEB_DIST=…/crates/ublx-web/dist` for a Dir mount (see UBLX `mise run web`).

Default `cargo install ublx` is TUI + `query` / `doctor` / `roots` only — no `serve` subcommand until you enable the feature.

| Flag | Description |
|------|-------------|
| `--host` | Bind address (default `127.0.0.1`) |
| `-p` / `--port` | Port (default `8787`) |
| `--open` | Open the listen URL in a browser after bind |

```bash
ublx serve .
ublx serve /path/to/project --port 8787 --open   # UI binary: opens the SPA
```

| Method | Path | Behavior |
|--------|------|----------|
| `GET` | `/health` | Liveness (`ok`, service, version, uptime) — panza |
| `GET` | `/roots` | Indexed project roots. Rows keep `path` and `current` and add `last_snapshot_ns`, `snapshot_rows`, `has_zahir`. Body stays a JSON **array** for the SPA |
| `GET` / `PUT` | `/roots/current` | Current root; `PUT` with `{"dir":"..."}` switches catalog (409 while snapshot running) |
| `GET` | `/doctor` | Diagnose report for current root (no `--fix`); same object as `ublx doctor --json` |
| `POST` | `/snapshot` | Start background snapshot (**202**). No `enhance_all` body. Auto-Zahir follows the built-in run rule |
| `GET` | `/snapshot` | Job status: `idle` / `running` / `done` / `failed` + last counts |
| `GET` | `/categories` | Distinct category strings for `?category=` |
| `GET` | `/entries` | List/filter (`category`, `min_size`, `max_size`, `contains`) |
| `GET` | `/entries/*path` | Detail; `?zahir=1` for nested Zahir JSON plus host-parsed `metadata_tables` / `writing_tables` / `template_views` when present |
| `GET` | `/delta` | Delta log; `?type=added\|mod\|removed` (`modified` → `mod`) |
| `GET` | `/lenses` | Lens names |
| `GET` | `/lenses/{name}` | Paths in a lens |

```bash
BASE=http://127.0.0.1:8787
curl -sS "$BASE/health" | jq .
curl -sS "$BASE/roots" | jq .
curl -sS "$BASE/doctor" | jq '{summary, schema_version, tree_newer_than_db}'
curl -sS -X POST "$BASE/snapshot"
curl -sS "$BASE/snapshot" | jq .   # poll until state != running
curl -sS "$BASE/entries?category=Code&contains=src" | jq '.[0:5]'
curl -sS -X PUT "$BASE/roots/current" \
  -H 'content-type: application/json' \
  -d '{"dir":"/path/to/other/indexed/project"}' | jq .
```

Categories are **exact / case-sensitive**. Root switch is blocked with **409** while a snapshot is `running`. Serve refuses a pre-0.4.0 catalog until migrate + snapshot finish. Hard nefax failures in the orchestrator can still process-exit (same as TUI on-demand snapshot).

## Examples

Interactive catalog (default):

```bash
ublx /path/to/your/project
```

CI or warm cache without TUI:

```bash
ublx --snapshot-only /path/to/project
ublx --snapshot-only --children /path/to/parent
```

Export after snapshot (auto-Zahir plus any later manual Enhance):

```bash
ublx --snapshot-only --export /path/to/project
```

HTTP API for agents / scripts (requires `--features serve` or `ui`; browser UI needs `ui`):

```bash
cargo install ublx --features ui   # or: brew install …
ublx serve /path/to/project --open
```

List installable themes:

```bash
ublx --themes
```

## Config vs CLI

Most behavior (theme, layout, `hash`, user `exclude`, etc.) lives in **global** and **local** `ublx.toml` files and hot-reloads in the TUI. Top-level flags cover **headless index/export**; `query` / `doctor` / `roots` / `serve` use the existing catalog (serve can also trigger a snapshot via `POST /snapshot`).

| Topic | Doc |
|-------|-----|
| All config keys | [Configuration](/configuration) |
| Path catalog vs Zahir | [Guide](/guides/path-only-vs-full-enhance) |
| Nefaxer indexing | [Nefaxer](/nefaxer/) |
| ZahirScan CLI (standalone) | [ZahirScan CLI](/zahirscan/cli) |

## Related

- [Install](/getting-started) — Homebrew, Cargo, prerequisites, first run
- [API (docs.rs)](https://docs.rs/ublx) — Rust crate
