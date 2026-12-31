---
outline: deep
---

# PEM certificate metadata

## `pem_metadata`

`.pem`, `.crt`, and `.cer` files are a first-class **Pem** type. ZahirScan inventories PEM blocks as text and reports certificate subject, issuer, SANs, and expiry. DER `.cer` / `.crt` is parsed when the file is not UTF-8 PEM. There is **no** chain validation, trust store, or signature check.

Private-key blocks (`PRIVATE KEY`, `RSA PRIVATE KEY`, `OPENSSH PRIVATE KEY`, and other labels containing `PRIVATE KEY`) record the label and that a key is present. Key bytes are never copied into metadata or templates.

| Field | Meaning |
|-------|---------|
| `file_size` | File size |
| `block_count` | Full block count |
| `blocks` | Capped inventory (omitted when empty) |

Each `blocks[]` row:

| Field | Meaning |
|-------|---------|
| `label` | PEM label (`CERTIFICATE`, `PRIVATE KEY`, …) or `CERTIFICATE` for DER |
| `subject`, `issuer` | Distinguished names when the block is an X.509 certificate |
| `not_before`, `not_after` | Validity window as UTC RFC 3339 |
| `sans` | Subject Alternative Names (capped; omitted when empty) |
| `private_key` | `true` when the block is a private key; omitted when false |

PEM files skip template mining so certificate and key bodies are not turned into templates or examples.

Related: [Supported formats](/zahirscan/formats), [Metadata overview](/zahirscan/metadata/).
