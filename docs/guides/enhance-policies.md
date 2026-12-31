# Enhance policies

0.4.0 snapshot auto-Zahir uses a **built-in kind/size rule** (see [Configuration](/configuration#zahir-run-rule)). `enable_enhance_all` is gone.

Optional `[[enhance_policy]]` rows may skip auto-Zahir for a path prefix. They do not replace the built-in table. The **longest matching** prefix wins.

Force-migrate of a pre-0.4.0 toml **drops** existing `[[enhance_policy]]` rows. Re-add a skip after migrate if you still need one.

## Fields

```toml
[[enhance_policy]]
path = "relative/prefix"
policy = "manual"   # skip auto-Zahir; or "auto" to leave the built-in rule in charge
```

- **`manual`** — skip auto-Zahir on snapshot under `path`; enrich via TUI / web **Enhance with ZahirScan**
- **`auto`** — do not skip; the kind/size rule still decides which files auto-run

## Example: skip vendor

```toml
[[enhance_policy]]
path = "packages/core/vendor"
policy = "manual"
```

Files under `packages/core/vendor` stay path-only on snapshot. Other files follow the built-in Zahir run rule.

TUI / web: **Space** → **p** on a **directory** row writes a subtree policy.

## Headless runs

Policies apply to `ublx --snapshot-only` the same as the TUI. `--full-snapshot` is gone. Manual Enhance still updates a file after snapshot.

See also [Path catalog vs Zahir](/guides/path-only-vs-full-enhance).
