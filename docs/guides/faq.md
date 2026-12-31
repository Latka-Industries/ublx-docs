# FAQ

Quick answers about UBLX, Nefaxer, and ZahirScan. For workflows and flags, see the [Guides overview](/guides/) and linked pages below.

## What is UBLX?

UBLX is a **catalog**, not a file manager. It turns **one folder into one ubli**: a per-root SQLite snapshot you browse in a flat TUI, enrich with ZahirScan, and query from the CLI. Indexing uses [Nefaxer](/nefaxer/); deep metadata uses [ZahirScan](/zahirscan/).

## How do the three projects fit together?

| Tool          | Role                                                                                                                                   |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Nefaxer**   | Parallel directory walk → SQLite snapshot, change detection, optional content hashes                                                   |
| **ZahirScan** | Template mining and per-format metadata during snapshot auto-Zahir and manual Enhance                                                  |
| **UBLX**      | TUI, lenses, Delta tab, config, headless `--snapshot-only` / `--export`, `query` / `doctor` / `roots` / `serve` (`--url` client), per-root cache |

See [Install](/getting-started), [Nefaxer UBLX integration](/nefaxer/ublx), and [ZahirScan UBLX integration](/zahirscan/ublx).

## Why are some rows missing Zahir JSON?

Snapshot writes the **path catalog first**, then auto-runs ZahirScan by a built-in kind/size rule (budget: 10,000 files or 2 GiB). Files that miss the rule, hit the budget, or sit under a `[[enhance_policy]]` `manual` prefix stay path-only until you **Enhance** them.

- Manual **Enhance with ZahirScan** (quick actions / multi-select) **updates** a file after snapshot
- Skip auto-Zahir for a subtree: `[[enhance_policy]]` with `policy = "manual"`
- `enable_enhance_all`, `--enhance-all`, and `--full-snapshot` are removed in 0.4.0

Details: [Path catalog vs Zahir](/guides/path-only-vs-full-enhance), [Enhance policies](/guides/enhance-policies), [Configuration](/configuration).

## Where is the index stored?

UBLX keeps a **per-root SQLite catalog** (ubli) under your user cache (`ubli/`, keyed by sanitized path + hash). One folder → one ubli. Nested catalogs stay distinct. Local project behavior lives in `.ublx.toml` or `ublx.toml` in the indexed directory. Nefaxer can also use a standalone `.nefaxer` index in-tree when you run the CLI directly.

## Is UBLX a file manager?

No. It is a catalog for **project trees**: one folder, one ubli, snapshot browse, lenses, Delta diffs, duplicate detection, and headless export — not drag-and-drop or bulk rename across the OS.

## How do I run UBLX without the TUI?

```bash
ublx --snapshot-only /path/to/project
ublx --snapshot-only --export /path/to/project
ublx --snapshot-only DIR [DIR…]
ublx --snapshot-only --children DIR
```

Agent loop: `ublx roots --json` → `ublx doctor DIR --json` → snapshot if stale → `ublx query DIR --json`. CLI `--json` objects include `schema_version: 1`.

See [CLI](/cli) and [Headless snapshot + export](/guides/headless-snapshot-export).

## What happens to a pre-0.4.0 catalog?

0.4.0 **force-migrates**. There is no old-format reader. `query` / `doctor` / `serve` refuse a pre-0.4.0 DB until you run `ublx` or `ublx --snapshot-only` in that directory. That rewrite resnapshots under the current excludes and Zahir rule, keeps lenses, and rewrites tomls (drops Enhance-as-setting keys). See [Configuration](/configuration#force-migrate-pre-040).

## Do I install `ublx-web`?

No. Users install **`ublx`**. 0.4.0 publishes every `ublx-*` crate, including `ublx-web`, at the linked workspace version. `ublx-web` on crates.io is the WASM UI **source**. `cargo install ublx --features ui` still embeds `assets/web-ui/` from the `ublx` tarball. Homebrew / git remain valid.

## Why is `ublx serve` a blank page / 404 on `/`?

Either the binary was built **without** `--features serve` / `ui` (so there is no `serve` subcommand), or it has `serve` but not `ui` (API-only: `GET /` is 404). Install with the SPA:

```bash
brew install Latka-Industries/ublx/ublx   # includes UI
cargo install ublx --features ui
```

Then `ublx serve . --open`. Log should mention `serve UI static mount (Embedded)`.

Default `cargo install ublx` is **TUI + query/doctor/roots** — no HTTP server. Add `--features serve` for API-only, or `--features ui` for serve + browser UI.

## Where is the Rust API documentation?

Each product menu in the top nav ends with **API reference** → [docs.rs](https://docs.rs) for `ublx`, `nefaxer`, and `zahirscan`. User guides on this site expand the GitHub READMEs.

## Do I need ZahirScan or Nefaxer installed separately?

UBLX bundles the stack for normal use. You may install **nefaxer** or **zahirscan** on their own for CLI-only indexing or batch extraction outside the TUI — see [Nefaxer install](/nefaxer/install) and [ZahirScan install](/zahirscan/install).

## What terminal do I need?

Truecolor (24-bit) and image support are expected; a [**Nerd Font**](https://github.com/ryanoasis/nerd-fonts) is strongly recommended. Optional helpers (`tree`, `resvg`, `pdftoppm` / `mutool`, `ffmpeg`, etc.) improve previews — listed in [Install](/getting-started#prerequisites).

Graphics-protocol previews (Kitty / iTerm2 / Sixel) need the terminal to answer capability queries. Over **SSH**, those queries often fail and the Viewer falls back to **halfblocks** unless the remote session still looks like your local terminal. See [Viewer images look blocky over SSH](#viewer-images-look-blocky-over-ssh).

## Viewer images look blocky over SSH

UBLX uses [ratatui-image](https://crates.io/crates/ratatui-image). If Settings → External apps shows **halfblocks** over SSH, the remote process did not detect Kitty / iTerm2 / WezTerm.

**1. Prefer the terminal’s own SSH** (when available): `wezterm ssh`, Kitty’s `kitten ssh`, etc. Plain `ssh` can still work if env is forwarded.

**2. Forward terminal identity (client + server)**

On the **client** (`~/.ssh/config`):

```sshconfig
Host your-server
  SendEnv TERM_PROGRAM TERM_PROGRAM_VERSION COLORTERM KITTY_WINDOW_ID
  # WezTerm / iTerm-family hint if the local shell does not already export it:
  SetEnv TERM_PROGRAM=WezTerm
```

Use the `TERM_PROGRAM` value that matches your app (`WezTerm`, `iTerm.app`, `kitty`, …). For Kitty, also forwarding `KITTY_WINDOW_ID` (and keeping `TERM=xterm-kitty`) helps.

On the **server** (`/etc/ssh/sshd_config` or a drop-in under `sshd_config.d/`):

```
AcceptEnv TERM_PROGRAM TERM_PROGRAM_VERSION COLORTERM KITTY_WINDOW_ID
```

Then reload sshd (`sudo systemctl reload sshd` on Fedora/systemd).

**3. Remote shell fallback** (put in `~/.zshrc` / `~/.bashrc` on the remote, or a file you `source`):

```bash
# Graphics-terminal hints for UBLX / ratatui-image over SSH
if [[ -n ${SSH_CONNECTION:-} ]]; then
  export TERM_PROGRAM="${TERM_PROGRAM:-WezTerm}"   # or kitty / iTerm.app
  # WezTerm only — safe no-op for other terminals:
  export WEZTERM_EXECUTABLE="${WEZTERM_EXECUTABLE:-1}"
fi
```

For Kitty-only remotes, prefer:

```bash
if [[ -n ${SSH_CONNECTION:-} ]]; then
  export TERM_PROGRAM="${TERM_PROGRAM:-kitty}"
  export TERM="${TERM:-xterm-kitty}"
fi
```

After reconnecting, open an image in the Viewer and check Settings → **Image protocol** — you want Kitty, iTerm2, or Sixel, not halfblocks.

## Is UBLX stable?

UBLX is in **active development** — expect breaking changes. Watch the [UBLX repo](https://github.com/Latka-Industries/UBLX) for releases.

## Something broke — where do I look?

1. [CLI](/cli) and [Configuration](/configuration)
2. Snapshot vs Zahir: [Path catalog vs Zahir](/guides/path-only-vs-full-enhance)
3. Keys and panes: [TUI overview](/tui/) and [Command mode & menus](/guides/command-mode-and-menus)
4. Open an issue on the relevant GitHub repo (UBLX, Nefaxer, or ZahirScan)
