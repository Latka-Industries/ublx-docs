---
outline: deep
---

# Logs & JSON metadata

Log and JSON files use structure heuristics — not [column statistics](/zahirscan/metadata/column-statistics). Logs may still produce [templates](/zahirscan/templates) from line patterns. Blank lines are recorded in `blank_line_count` and are not emitted as empty templates.

## `log_metadata`

| Field | Meaning |
|-------|---------|
| `byte_count`, `line_count` | Size |
| `line_ending` | `lf`, `crlf`, or `cr` |
| `max_line_length`, `blank_line_count` | Line shape |
| `has_timestamps` | Heuristic: ISO8601 or Unix epoch on early lines |

## `json_metadata`

| Field | Meaning |
|-------|---------|
| `byte_count`, `line_count` | Size |
| `line_ending`, `max_line_length`, `blank_line_count` | Line shape |
| `root_type` | `array` or `object` |
| `root_array_length`, `root_object_key_count` | Top-level size |
| `max_depth` | Nesting depth |
| `pretty_printed` | Heuristic from newlines after `{`, `[`, `,` |

JSON [templates](/zahirscan/templates) keep one-level `pattern` strings (`{"user": {2 keys}}`). Nested objects and arrays may add optional `nested_paths` with dotted keys and example values, capped at depth 4. Empty `nested_paths` is omitted.

Related: [Metadata overview](/zahirscan/metadata/), [Template mining](/zahirscan/templates).
