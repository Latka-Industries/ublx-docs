---
outline: deep
---

# Code metadata

## `code_metadata`

Source and script files detected as **Code** (extension + optional shebang via Linguist):

| Field | Meaning |
|-------|---------|
| `script_type` | Linguist language |
| `byte_count`, `line_count` | Size |
| `bom` | Byte order mark when present |
| `line_ending` | `lf`, `crlf`, `cr`, or `mixed` |
| `trailing_newline`, `max_line_length`, `blank_line_count` | Line shape |
| `indentation` | `spaces`, `tabs`, or `mixed` on first non-blank lines |
| `imports` | Compact import / include list when present (capped; omitted when empty) |
| `functions` | Top-level functions and methods: `name`, optional `signature` (capped) |
| `types` | Classes, structs, enums, traits, interfaces: `name`, optional `kind` (capped) |
| `comments` | Short comment or doc excerpts when cheap (capped) |
| `sketch_truncated` | `true` when a sketch list hit its cap or the scan stopped at the byte limit |

The structure sketch is a local, deterministic line scan. It does not dump the full source. Empty sketch fields are omitted so older readers stay compatible. Code files still skip template mining.

Related: [Metadata overview](/zahirscan/metadata/), [Supported formats](/zahirscan/formats).
