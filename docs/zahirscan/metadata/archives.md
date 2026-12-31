---
outline: deep
---

# Archive metadata

ZIP, TAR-family, and 7z archives are containers. ZahirScan lists headers and skips template mining. Archives are not unpacked into templates.

## `zip_metadata`

| Field | Meaning |
|-------|---------|
| `file_size`, `file_count` | Archive size and entry count |
| `entries` | `{ path, uncompressed_size, compressed_size, detected_type, modified, compression_method }[]` |
| `total_uncompressed`, `total_compressed` | Summed sizes |
| `entry_type_counts` | Counts by detected `FileType` |
| `comment` | ZIP archive comment |

OS junk paths (`__MACOSX`, `.DS_Store`, `Thumbs.db`, …) are filtered from listings.

## `archive_metadata`

TAR and compressed TAR variants (`tar`, `tar.gz`, `tgz`, `tar.bz2`, `tar.xz`):

| Field | Meaning |
|-------|---------|
| `format` | Archive variant |
| `file_count`, `entries` | `{ path, size }[]` |
| `compressed_size`, `uncompressed_size` | On-disk vs summed entry sizes |
| `truncated`, `note` | Listing limits; compressed TAR may omit full entry list |

## `sevenz_metadata`

`.7z` archives (`FileType` **SevenZip**). Listing is header-only: solid blocks are not inflated.

| Field | Meaning |
|-------|---------|
| `file_size`, `file_count` | Archive size and listed file-entry count |
| `entries` | `{ path, uncompressed_size, compressed_size, detected_type }[]` |
| `total_uncompressed`, `total_compressed` | Summed declared sizes (`total_compressed` when packed sizes are present) |
| `entry_type_counts` | Counts by detected `FileType` |
| `encrypted` | Header or content encryption |
| `truncated`, `note` | Caps hit, or listing skipped for an encrypted header |

Encrypted headers skip listing rather than failing the scan. Declared entry counts and uncompressed totals are capped as a decompress-bomb guard. OS junk paths (`__MACOSX`, `.DS_Store`, `Thumbs.db`, …) are filtered from listings.

Related: [Metadata overview](/zahirscan/metadata/), [Supported formats](/zahirscan/formats).
