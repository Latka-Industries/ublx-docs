# Path catalog vs Zahir

UBLX separates **fast indexing** from **deep metadata**. Snapshot writes the path catalog first so another process can read path rows while Zahir patches.

## Defaults (0.4.0)

| Stage | On snapshot | Catalog contains |
|------|-------------|------------------|
| **Path catalog** | Nefaxer walk, committed first | Paths, categories, filetype hints |
| **Auto-Zahir** | Built-in kind/size rule + budget | Zahir JSON for eligible files |
| **Manual Enhance** | Update action after snapshot | Zahir JSON for the files you enhance |

`enable_enhance_all`, `--enhance-all`, and `--full-snapshot` are removed. Auto-Zahir is not a setting.

Always auto-run when non-empty: media, tables, documents, models, archives, and settings formats listed in [Configuration](/configuration#zahir-run-rule). Code / Text / Markdown / Log auto-run at ≥ 4 KiB. Unknown never auto-runs. Budget: 10,000 files or 2 GiB.

## When rows stay path-only

- Files that miss the kind/size rule
- Auto-Zahir budget spent
- Subtree `[[enhance_policy]]` with `policy = "manual"`
- Trees where you only need **Delta** / duplicate / path navigation

## When to wait for Zahir or Enhance

- Rich Viewer extras plus Templates / Metadata / Writing
- Headless export pipelines — snapshot first (`ublx --snapshot-only`), then `--export` once Zahir JSON exists
- A few files after a budget stop — **Space** → **z**

## Manual Enhance

**Enhance with ZahirScan** from quick actions or multi-select **updates** a file. It still works while background Zahir is running. It is not a config flag.

## Tradeoffs

| Approach | Speed | Depth | Best for |
|----------|-------|-------|----------|
| Path catalog (before auto-Zahir drains) | Fastest readable catalog | Shallow | Exploration, huge trees |
| Built-in auto-Zahir | Medium | Deep on eligible files | Default 0.4.0 snapshot |
| `manual` prefix skip | Fast under that prefix | Path-only until Enhance | Vendor / generated trees |
| Manual Enhance | Pay per file | Deep where needed | Archives, occasional deep dives |

Next: [Enhance policies](/guides/enhance-policies), [Headless snapshot + export](/guides/headless-snapshot-export).
