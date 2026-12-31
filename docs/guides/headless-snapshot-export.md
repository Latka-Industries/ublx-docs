# Headless snapshot + export

Use UBLX without the TUI for automation, CI, or batch artifacts.

## Snapshot only

```bash
ublx --snapshot-only /path/to/project
```

Creates or updates the SQLite snapshot (ubli) and writes local config if the directory had none. Snapshot writes the path catalog, then auto-Zahir using the built-in run rule. `--full-snapshot` is gone.

## Batch many catalogs

One folder → one ubli.

```bash
ublx --snapshot-only DIR [DIR…]
ublx --snapshot-only --children DIR
```

`--children` snapshots each **immediate** subdirectory of `DIR` as its own catalog. It does not snapshot `DIR` itself. Hidden names and built-in artifact / default-exclude names are skipped. Grandchildren are not separate roots.

Multiple `DIR`s or `--children` without `--snapshot-only` fail closed. `--export` applies to one catalog. A failed root does not stop the rest of the batch; the process exits non-zero if any root failed.

## Agent loop

```text
ublx roots --json
ublx doctor DIR --json
ublx --snapshot-only DIR     # if last_snapshot_ns is stale or tree_newer_than_db is true
ublx query DIR --json
```

CLI `--json` includes `schema_version: 1`.

## Export flat Zahir JSON

```bash
ublx --snapshot-only --export /path/to/project
```

Writes one JSON file per path that already has Zahir JSON under `ublx-export/` (flat `{path}.json` layout). Snapshot auto-Zahir fills eligible files; manual Enhance can add more before a later export.

## Suggested pipeline

1. Snapshot: `ublx --snapshot-only`
2. Optional: **Enhance** path-only files you care about
3. Export: `ublx --snapshot-only --export` or `ublx --export`

Or one shot: `ublx --snapshot-only --export`.
