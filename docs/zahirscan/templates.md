---
outline: deep
---

# Template mining

ZahirScan compresses repetitive structure into **templates** and attaches **metadata** blocks per file type. Prose style metrics live separately under [Writing footprint](/zahirscan/writing-footprint). Format-specific fields and [column statistics](/zahirscan/metadata/column-statistics) are under [Metadata extraction](/zahirscan/metadata/).

Not every format produces templates. Many files return `templates: []` and instead ship **metadata** (including `columns` stats for tables). UBLX maps these fields to the **Templates**, **Writing**, and **Metadata** panes.

## Templates

A **template** is one recurring pattern with placeholders. They are stored in the top-level `templates` array (and mirrored inside the phase-2 `MiningResult` when present).

### Template object

```json
{
  "pattern": "[DATE] [TIME] ERROR: Process [POS:3] failed",
  "count": 842,
  "examples": {
    "POS:3": ["1234", "5678", "9012"]
  }
}
```

| Field | Meaning |
|-------|---------|
| `pattern` | Structure with bracketed placeholders — e.g. `[POS:n]`, `[HEADER:2]`, `[LIST:12]:type=unordered`, `[WORD:0]` |
| `count` | Lines, JSON records, or structural elements matching this pattern |
| `examples` | Sample values per placeholder key (`BTreeMap`, keys sorted; count capped by config) |
| `nested_paths` | Optional JSON dotted paths (`user.name`, `tags[]`, `orders[].sku`) with example values. Omitted when empty so flat JSON cards stay unchanged |

Output sorts templates by **`count`** descending (most common first).

Empty or whitespace-only `pattern` rows are omitted. Blank lines are counted in `blank_line_count` on log, JSON, and code metadata, not as a template.

### Placeholder families (by category)

| Category | Typical placeholders |
|----------|----------------------|
| Logs | `[POS:n]`, typed date/time tokens, literals for fixed columns |
| Plain text / HTML / EPUB body | `[WORD:n]`, `[PREFIX]`, `[SUFFIX]`, shape groups like length + ending punctuation |
| Markdown | `[HEADER:level]`, `[LIST:n]:type=…`, `[CODE_BLOCK:…]:lang=…`, `[PARAGRAPH:n]:quotes=…` |
| JSON | One-level keys stay literal in `pattern`; nested objects/arrays collapse to `{N keys}` / `[N items]`. Optional `nested_paths` keeps nested keys literal |

## Mining result & compression

Phase 2 builds a **`MiningResult`** (embedded in Zahir output alongside top-level fields):

| Field | Description |
|-------|-------------|
| `templates` | Mined patterns; `[]` if format skips mining or nothing repeats |
| `original_tokens` | Estimated source tokens |
| `compressed_tokens` | Estimated tokens after template representation |
| `token_reduction_percent` | Percent reduction vs original |
| `writing_footprint` | Optional — see [Writing footprint](/zahirscan/writing-footprint) |

Top-level **`Output`** always includes `templates`. **Full mode** (`-f`) also adds file-level stats and `compression`:

```json
{
  "compression": {
    "original_tokens": 120000,
    "compressed_tokens": 18000,
    "reduction_percent": 85.0
  }
}
```

Typical reduction on template-eligible content is **80–95%**. Column-heavy files gain more from [column statistics](/zahirscan/metadata/column-statistics) than from templates.

## Results per category

### Categories that mine templates

| Category | Formats | Mining approach | Writing footprint |
|----------|---------|-----------------|-------------------|
| **Logs** | Plain, JSON logs, structured logs | Per-line token positions; static tokens literal, variable slots → placeholders | No |
| **Plain text** | `.txt`, generic text | Sentence n-grams / phrases; shape fallback if no exact match | Yes |
| **Markdown** | `.md` | Document structure (headers, lists, code blocks) + sentence shapes in paragraphs | Yes |
| **HTML** | `.html`, `.htm` | Visible body text → same as plain text | Yes |
| **JSON** | `.json` | One-level key patterns; nested objects/arrays may add `nested_paths` | No |
| **EPUB** | `.epub` | Spine body text → plain-text pipeline (skipped if DRM/encrypted) | Yes when body parsed |

**Example patterns**

```text
# Log line
2025-01-15T10:00:01Z ERROR service [POS:4] connection reset

# Markdown structure
[HEADER:2]
[LIST:8]:type=unordered
[PARAGRAPH:32]:quotes=true

# JSON record (illustrative)
{"level":"INFO","service":"api","msg":"[WORD:2]"}

# Shape fallback (plain text / HTML / EPUB)
[SHAPE:14_words_period]
```

### Categories with metadata only (`templates: []`)

| Category | Formats | Primary JSON blocks |
|----------|---------|---------------------|
| **Delimited text** | CSV, TSV, tab, psv | `csv_metadata` + [column stats](/zahirscan/metadata/column-statistics) |
| **Columnar binary** | Parquet, Arrow, Avro, ORC | `parquet_metadata`, `arrow_ipc_metadata`, … + `columns` |
| **Scientific arrays** | NumPy, HDF5, NetCDF, Zarr, `.tet`, MATLAB, MTX | Format-specific `*_metadata` — see [scientific arrays](/zahirscan/metadata/scientific-arrays) |
| **Documents** | DOCX, XLSX, PPTX, PDF, EPUB (metadata path) | `docx_metadata`, `pdf_metadata`, … |
| **Settings** | INI, TOML, YAML, XML | Recursive schema stats, no line templates |
| **SQLite** | `.db`, … | `sqlite_metadata` with per-table column info |
| **Models** | ONNX, GGUF, TFLite, Safetensors, WASM | Graph/tensor/module summaries; WASM is not executed |
| **Archives / media / code** | ZIP, TAR, 7z, images, video, audio, source files | Entry lists, probes, `code_metadata` |
| **Jupyter notebooks** | `.ipynb` | `jupyter_metadata` (kernel, cell counts, compact sketch); notebooks are not executed |
| **PEM certificates** | `.pem`, `.crt`, `.cer` | `pem_metadata` (subject, issuer, SANs, expiry); private-key bytes are not mined |
| **EML email** | `.eml` | `eml_metadata` (from, to, subject, date, attachment names, short body sketch); full bodies are not mined |

See [Metadata extraction](/zahirscan/metadata/) for field-by-field descriptions.

## Output modes

| Mode | CLI | Templates | Writing footprint | Column / format metadata |
|------|-----|-----------|-------------------|--------------------------|
| **Templates-only** (default) | (none) | ✓ | Text-like only | When the format pipeline provides it |
| **Full** | `-f` | ✓ | ✓ | All `*_metadata` blocks + `compression`, timings, byte/line counts |

Use **full** for debugging; use **templates-only** for production, UBLX enhance, and sharing smaller JSON.

## Privacy

`-r` / `--redact` replaces filesystem paths with `***/filename.ext` in output JSON.

`-s` / `--redact-secrets` is opt-in. When set, likely secrets in template patterns, placeholder examples, nested JSON paths, and cheap metadata strings are replaced with `[REDACTED]`. Default templates-only JSON stays unchanged. `-r` and `-s` combine independently.

Related: [Writing footprint](/zahirscan/writing-footprint), [Metadata extraction](/zahirscan/metadata/), [CLI](/zahirscan/cli).
