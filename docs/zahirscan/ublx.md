# UBLX integration

UBLX treats ZahirScan as the **enrichment layer** on top of Nefaxer’s path catalog.

```
Directory → Nefaxer (index) → UBLX (browse) → ZahirScan (auto-Zahir / Enhance → Zahir JSON)
```

## When ZahirScan runs

| Trigger | Behavior |
|---------|----------|
| **Snapshot** | Path catalog first, then auto-Zahir by the built-in kind/size rule and budget |
| **`[[enhance_policy]]` `policy = "manual"`** | Skip auto-Zahir under that prefix |
| **Quick actions / multi-select** | Manual **Enhance with ZahirScan** updates selected rows |

`enable_enhance_all` is removed in 0.4.0. Longest matching `path` prefix wins for a skip; otherwise the built-in rule applies. See [UBLX Configuration](/configuration) and [Enhance policies](/guides/enhance-policies).

## What UBLX shows

| UBLX pane | ZahirScan data |
|-----------|----------------|
| **Templates** | Patterns + placeholder examples ([Templates](/tui/right-pane/templates), **v0.2.4+**) |
| **Metadata** | Key/value and typed column tables |
| **Writing** | Writing footprint stats |
| **Viewer** | Format-specific previews (markdown, images, `.tet` summary, etc.) |

## Export

- **TUI:** Command Mode **x** → `ublx-export/` flat `{path}.json`
- **Headless:** `ublx --snapshot-only --export` — see [Headless snapshot + export](/guides/headless-snapshot-export)

Export writes Zahir JSON already in the catalog. Snapshot auto-Zahir fills eligible files; manual Enhance can add more.

## Standalone vs through UBLX

| Approach | Best for |
|----------|----------|
| **`zahirscan -i ...`** | One-off files, debugging `-f` / `-r`, custom output folder |
| **UBLX snapshot / Enhance** | Project catalogs, TUI previews, lens/export workflows |

Start with [Path catalog vs Zahir](/guides/path-only-vs-full-enhance) to choose a workflow.
