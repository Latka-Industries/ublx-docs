---
outline: deep
---

# Jupyter notebook metadata

## `jupyter_metadata`

`.ipynb` files are a first-class **Jupyter** type. ZahirScan reads notebook JSON locally: kernelspec / language, cell counts by type, and a compact sketch of markdown vs code cells. Notebooks are **never executed**, and full cell sources are not dumped.

| Field | Meaning |
|-------|---------|
| `file_size` | File size |
| `nbformat`, `nbformat_minor` | Notebook format version |
| `kernel_name` | `metadata.kernelspec.name` |
| `language` | Kernel language, or `metadata.language_info.name` |
| `cell_count` | Total cells |
| `code_cell_count`, `markdown_cell_count`, `raw_cell_count` | Counts by `cell_type` |
| `cells` | Compact sketch: `{cell_type, preview}` (capped; omitted when empty) |
| `sketch_truncated` | `true` when the cell list hit its cap or a preview was shortened |

`preview` is the first non-empty source line, truncated. Empty sketch fields are omitted so older readers stay compatible. Notebooks skip template mining.

Related: [Supported formats](/zahirscan/formats), [Metadata overview](/zahirscan/metadata/).
