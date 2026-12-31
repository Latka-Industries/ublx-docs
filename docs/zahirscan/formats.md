# Supported formats

ZahirScan detects format from content and path, then runs the appropriate metadata and (where applicable) template pipeline.

## Logs & text

| Format | Extensions |
|--------|------------|
| Logs (plain or structured) | `.log` |
| JSON-formatted logs | `.json` |
| Plain text | `.txt` |
| Markdown | `.md`, `.markdown` |

## Documents

| Format | Extensions |
|--------|------------|
| Word documents | `.docx` |
| Excel workbooks | `.xlsx` |
| PowerPoint decks | `.pptx` |
| PDF | `.pdf` |
| EPUB e-books | `.epub` |

## Settings & structured text

| Format | Extensions |
|--------|------------|
| INI / config | `.ini`, `.cfg` |
| TOML | `.toml`, `.lock` |
| YAML | `.yaml`, `.yml` |
| XML | `.xml` |
| Value delimited | `.csv`, `.tsv`, `.tab`, `.psv` |
| JSON / JSON-lines | `.json` |
| HTML | `.html`, `.htm` |

## Tabular & columnar

| Format | Extensions |
|--------|------------|
| Parquet | `.parquet` |
| Arrow IPC / Feather | `.arrow`, `.feather`, `.ipc` |
| Avro | `.avro` |
| ORC | `.orc` |
| NumPy | `.npy`, `.npz` |
| HDF5 | `.h5`, `.hdf5` |
| NetCDF | `.nc`, `.cdf` |
| Matrix Market | `.mtx` |
| MATLAB | `.mat` |
| Zarr | `.zarr` |
| [Tetration](https://docs.tetration.sh/format/) | `.tet` |

## Python pickle

| Format | Extensions | Notes |
|--------|------------|-------|
| Python pickle | `.pickle`, `.pkl` | `.pickle` always; `.pkl` when bytes look like Python serialization |

ZahirScan **does not unpickle** files. It walks opcodes read-only (like `pickletools`) and records protocol, import references, frame stats, and a heuristic `content_hint` (`tabular`, `ml_model`, `numeric_array`, `builtin_containers`). Large array payloads are skipped by length.

See [Python pickle metadata](/zahirscan/metadata/pickle).

## Jupyter notebooks

| Format | Extensions |
|--------|------------|
| Jupyter notebook | `.ipynb` |

`.ipynb` is detected by extension, including paths that do not exist on disk. ZahirScan **does not execute** notebooks. `jupyter_metadata` records kernelspec / language, cell counts by type, and a compact capped sketch of markdown vs code cells.

See [Jupyter notebook metadata](/zahirscan/metadata/jupyter).

## PEM certificates

| Format | Extensions |
|--------|------------|
| PEM / certificates | `.pem`, `.crt`, `.cer` |

`.pem`, `.crt`, and `.cer` are detected by extension. ZahirScan parses PEM as text and reports certificate inventory: subject, issuer, SANs, and expiry. DER `.cer` / `.crt` is parsed when the file is not UTF-8 PEM. There is **no** chain validation or signature check. Private-key blocks record the label and that a key is present; key bytes are not copied into templates or examples.

See [PEM certificate metadata](/zahirscan/metadata/pem).

## EML email

| Format | Extensions |
|--------|------------|
| EML email | `.eml` |

`.eml` is detected by extension, including paths that do not exist on disk. ZahirScan parses MIME headers and reports from, to, subject, date, and attachment names. A short body sketch is enough; the full message and attachment bytes are not dumped. `.eml` is not treated as source (`Code`).

See [EML email metadata](/zahirscan/metadata/eml).

## Models

| Format | Extensions |
|--------|------------|
| ONNX | `.onnx` |
| GGUF | `.gguf` |
| TensorFlow Lite | `.tflite` |
| Safetensors | `.safetensors` |
| WebAssembly | `.wasm` |

`.wasm` is detected by extension, or by the `\0asm` magic when the extension is unknown. ZahirScan **does not execute** modules. `wasm_metadata` validates the header and reports version plus capped sections, imports, and exports. `.wat` / `.wast` stay source (`Code`).

See [Model metadata](/zahirscan/metadata/models).

## Archives

| Format | Extensions |
|--------|------------|
| ZIP | `.zip` |
| 7z | `.7z` |
| TAR | `.tar` |
| TAR.GZ | `.tar.gz`, `.tgz` |
| TAR.BZ2 | `.tar.bz2` |
| TAR.XZ | `.tar.xz` |

`.7z` is detected by extension, or by the 7z signature when the extension is unknown. ZahirScan **does not unpack** archives into templates. `sevenz_metadata` lists header-only entries, sizes, and counts. Encrypted headers skip listing; declared entry counts and uncompressed totals are capped.

See [Archive metadata](/zahirscan/metadata/archives).

## Code & scripts

| Format | Extensions |
|--------|------------|
| Linguist-style source (by extension) | `.py`, `.rs`, `.js`, `.ts`, `.go`, `.java`, … |
| Makefile | `Makefile` |
| Dockerfile | `Dockerfile` |
| Shell / script (shebang) | `.sh`, `.bash`, `.zsh`, `.py`, `.rb`, `.pl` |

Code files record language and line facts, plus an optional compact structure sketch (`imports`, `functions`, `types`, `comments`). See [Code metadata](/zahirscan/metadata/code).

## Media

| Format | Extensions |
|--------|------------|
| Images | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.bmp`, `.tif`, `.tiff`, `.ico`, `.svg` |
| Video | `.mp4`, `.mkv`, `.avi`, `.mov`, `.wmv`, `.flv`, `.webm`, `.m4v`, `.3gp`, `.ogv` |
| Audio | `.mp3`, `.flac`, `.wav`, `.m4a`, `.aac`, `.ogg`, `.opus`, `.wma`, `.ape`, `.dsd`, `.dsf`, `.aif`, `.aiff`, `.aifc` |

SVG is classified as Image. Dimensions come from root `width`/`height`/`viewBox` when absolute; see [Media metadata](/zahirscan/metadata/media).

## Databases

| Format | Extensions |
|--------|------------|
| SQLite | `.db`, `.sqlite`, `.sqlite3` |

What each category extracts is summarized under [Metadata extraction](/zahirscan/metadata/).
