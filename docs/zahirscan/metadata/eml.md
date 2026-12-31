---
outline: deep
---

# EML email metadata

## `eml_metadata`

`.eml` files are a first-class **Eml** type. ZahirScan parses MIME headers and reports from, to, subject, date, and attachment names. A short body sketch is enough; the full message and attachment bytes are not dumped.

| Field | Meaning |
|-------|---------|
| `file_size` | File size |
| `from`, `to`, `cc` | Decoded address headers (omitted when empty) |
| `subject` | Decoded subject (omitted when empty) |
| `date` | `Date` header (omitted when empty) |
| `message_id` | `Message-ID` header (omitted when empty) |
| `content_type` | Root MIME type (omitted when empty) |
| `attachment_count` | Full attachment count |
| `attachments` | Capped inventory (omitted when empty) |
| `body_preview` | Short collapsed body sketch (omitted when empty) |

Each `attachments[]` row:

| Field | Meaning |
|-------|---------|
| `filename` | Name from `Content-Disposition` or `Content-Type` |
| `content_type` | Attachment MIME type |
| `size_hint` | Decoded body length in bytes when known |

EML files skip template mining so MIME bodies are not turned into templates or examples.

Related: [Supported formats](/zahirscan/formats), [Metadata overview](/zahirscan/metadata/).
