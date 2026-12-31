---
outline: deep
---

# HTML metadata

## `html_metadata`

| Field | Meaning |
|-------|---------|
| `file_size` | File size |
| `title`, `meta_description`, `lang`, `charset`, `has_viewport` | Document head. `title` is whitespace-normalized |
| `link_count`, `stylesheet_count`, `script_count`, `style_count` | Resources |
| `heading_count`, `h1_count` … `h6_count` | Heading counts (full document) |
| `headings` | Compact heading list: `{level, text}` (capped; omitted when empty) |
| `links` | Compact link list: `{href, text}` (capped; omitted when empty) |
| `sketch_truncated` | `true` when a heading or link list hit its cap or an excerpt was shortened |
| `img_count`, `table_count`, `form_count`, `p_count`, `ul_count`, `ol_count` | Elements |
| `iframe_count`, `article_count`, `nav_count`, `section_count`, `header_count`, `footer_count`, `main_count` | Landmarks |
| `plain_text_len`, `word_count` | Visible body text (excludes script/style) |

The structure sketch is additive. Existing count fields stay. Empty sketch fields are omitted so older readers stay compatible.

Body text also feeds **`writing_footprint`** when mined — see [Writing footprint](/zahirscan/writing-footprint).

Related: [Metadata overview](/zahirscan/metadata/).
