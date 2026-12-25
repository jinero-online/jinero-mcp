# Jinero MCP Server

[![jinero-mcp MCP server](https://glama.ai/mcp/servers/jinero-online/jinero-mcp/badges/card.svg)](https://glama.ai/mcp/servers/jinero-online/jinero-mcp)
[![smithery badge](https://smithery.ai/badge/design-astepanov/jinero)](https://smithery.ai/servers/design-astepanov/jinero)

**`online.jinero/jinero`** — a hosted, remote [Model Context Protocol](https://modelcontextprotocol.io) server that gives AI agents (Claude, Cursor, Cline, Zed, Gemini CLI…) the design tools of [jinero.online](https://jinero.online/dev/mcp?ref=github): **26 read-only tools** for fonts (search by name or by mood, similar fonts, CSS, files, recognition from an image), SVG icons (260,000 icons from 175 packs, whole matching sets, license of every pack), color math (WCAG contrast, shades, naming, palette extraction), curated palettes, code minify/convert/detect, SVG optimization and SCSS helpers.

- **Endpoint:** `https://jinero.online/mcp` (Streamable HTTP)
- **Auth:** none — anonymous & free, rate-limited at 60 req/min per IP (plus per-tool caps on heavy tools, see below)
- **Registry:** [`online.jinero/jinero`](https://registry.modelcontextprotocol.io/v0/servers?search=jinero) in the official MCP registry
- **Manifest:** [`/.well-known/mcp/server.json`](https://jinero.online/.well-known/mcp/server.json)
- **Human docs:** [jinero.online/dev/mcp](https://jinero.online/dev/mcp) — full reference with example responses

## Connect

**Claude Code (CLI):**

```bash
claude mcp add --transport http jinero https://jinero.online/mcp
```

**Claude Desktop / Cursor / Cline (config):**

```json
{
  "mcpServers": {
    "jinero": { "type": "http", "url": "https://jinero.online/mcp" }
  }
}
```

Older stdio-only clients can bridge with `npx mcp-remote https://jinero.online/mcp`.

## What to ask

- "Find a calm serif with Ukrainian letters for a cookbook, open license only."
- "This font is paid. What looks like it and is free for commercial use?"
- "Which font is on this screenshot? Give me the @font-face CSS."
- "I need home, search, cart, user and settings icons in one outline style. Put them in as inline SVG."
- "Check that this text color is readable on this background."

## Trust & safety

Every tool declares MCP annotations, verifiable in `tools/list`:

- all 26 tools are **`readOnlyHint: true`** and **`idempotentHint: true`**;
- submitted code/SVG is parsed and transformed as text — **never executed, never stored**;
- uploaded images (font recognition, color extraction) are processed in memory and deleted immediately;
- only three tools fetch a user-supplied URL (`recognize_font`, `extract_colors`, `svg_to_datauri`) — marked `openWorldHint: true`, with SSRF-guarded, size-capped fetches.

> **A note for automated risk scanners:** some directories classify `minify_code`, `convert_code`, `generate_clamp` or `recognize_font` as "write" tools based on their verbs. They are pure functions — text/math in, text out; nothing on the server or the caller's side is modified. The authoritative signal is the `readOnlyHint: true` annotation each of the 26 tools declares in `tools/list` (snapshotted in [`tools.json`](tools.json)).

## Rate limits

The whole endpoint is capped at **60 requests/min per IP**. On top of that, compute-heavy tools enforce their own per-tool per-IP caps (server v1.4.0+), returned as a clean tool error with a retry hint when exceeded — each cap is also stated in the tool's description:

| Tool | Cap | Why |
|---|---|---|
| `recognize_font` | 5/min | CNN model inference |
| `extract_colors` | 10/min | image analysis subprocess |
| `find_fonts_by_style` | 30/min | ranks the whole catalog on every call |
| `search_icons` | 30/min | semantic search over all icons |
| `get_icon_svg` | 20/min | returns up to 20 files per call |
| `minify_code`, `convert_code`, `optimize_svg` | 30/min | parser subprocesses |
| `svg_to_datauri` | 30/min | may fetch external URLs |

## Tests & CI

[`tests/tools.test.mjs`](tests/tools.test.mjs) exercises **every declared tool** against the live endpoint (zero dependencies, Node 20+):

```bash
npm test
```

CI runs the suite on every push and weekly ([workflow](.github/workflows/test.yml)), and [`tools.json`](tools.json) is a committed snapshot of the live `tools/list` — schemas and annotations included (`npm run update-snapshot` to refresh).

## Try it without a client

```bash
# List all tools
curl -s -X POST https://jinero.online/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

More runnable examples in [`examples/`](examples/).

## Tool reference

Generated from the live `tools/list` of the current server version.

### Fonts

#### `search_fonts`

Search the font catalog by name, category, style tags, license, language coverage, variable/monospace flags and style count. Returns a paginated list of families with their licenses. To find a font by its look or mood use find_fonts_by_style, to find look-alikes use find_similar_fonts.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `name` | string | Fuzzy name match. |
| `category` | string | Comma-separated categories, e.g. 'serif,sans'. |
| `langs` | string | Comma-separated scripts, ALL must be supported, e.g. 'latin,cyrillic'. One of: latin, latin-ext, cyrillic, ukrainian, greek, vietnamese, arabic, hebrew, devanagari, bengali, tamil, telugu, thai, khmer, korean, japanese, chinese. |
| `style` | string | Comma-separated style tags, e.g. 'handwriting,condensed' — ALL must match. One of: handwriting, script, display, slab, rounded, condensed, expanded, stencil, pixel, blackletter, outline, retro. |
| `license` | string: open | 'open' keeps only open licenses (OFL, Apache, MIT, public domain…). Most of the catalog is free for personal use only. |
| `variable` | boolean | Only variable fonts. |
| `monospace` | boolean | Only monospace fonts. |
| `styles_min` | integer | Minimum number of styles. |
| `styles_max` | integer | Maximum number of styles. |
| `order` | string: likes \| downloads \| views \| name \| created_at | Sort field, default 'likes'. |
| `sort` | string: asc \| desc | Sort direction. |
| `per_page` | integer | Results per page (default 24). |
| `page` | integer | Page number. |

#### `find_fonts_by_style`

Find fonts by how they look and feel, not by name: "a calm serif for a cookbook", "something spooky for a Halloween flyer", "like Futura but narrow and with Cyrillic". Translate the user's wish into the parameters below, the way a type designer would, and leave out what you would only be guessing: 2 to 4 parameters usually work best. Searches 131,000+ measured families. Most of the catalog is free for personal use only, so pass license: "open" for commercial work. Every result has its license and a short description of its look. Limited to 30 calls per minute.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `mood` | array of string | How the font should feel, the most important first, up to 5. Awkward is clumsy and uneven, Competent is clear and reliable, Fancy is ornate, Loud shouts from a poster, Sincere is warm and honest, Stiff is strict. One of: Active, Artistic, Awkward, Business, Calm, Childlike, Competent, Cute, Excited, Fancy, Futuristic, Happy, Innovative, Loud, Playful, Rugged, Sincere, Sophisticated, Stiff, Vintage. |
| `avoid` | array of string | Moods that would spoil the job. One of: Active, Artistic, Awkward, Business, Calm, Childlike, Competent, Cute, Excited, Fancy, Futuristic, Happy, Innovative, Loud, Playful, Rugged, Sincere, Sophisticated, Stiff, Vintage. |
| `kind` | array of string | Type of letters, 0 to 2. Serif/Modern has high contrast and suits fashion, Serif/Old Style Garalde suits books, Script/Handwritten is everyday handwriting, Script/Informal is casual sign lettering, Script/Formal is calligraphy, Theme/Woodtype is western and old signs. One of: Sans/Geometric, Sans/Humanist, Sans/Rounded, Sans/Superellipse, Serif/Transitional, Serif/Modern, Serif/Old Style Garalde, Script/Handwritten, Script/Informal, Script/Formal, Theme/Techno, Theme/Brush, Theme/Distressed, Theme/Wacky, Theme/Pixel, Theme/Woodtype, Theme/Blackletter, Theme/Stencil, Theme/Art Deco. |
| `theme` | array of string | Shelf of a large font library, 0 to 2. Leave out for ordinary text and brand fonts. One of: handwritten, calligraphy, brush, graffiti, messy pen, baseball script, school script, cartoon, comic, decorative, curly, retro, groovy 70s, western, old school, typewriter, initials, eroded, destroyed, distorted, horror, halloween, christmas, valentine, stencil army, fire and ice, sci-fi, square techno, lcd display, medieval, modern gothic, celtic, east asian look, arabic look, russian look, greek and roman look, mexican look. |
| `name_words` | array of string | Lowercase English nouns that names of fitting fonts may contain when the subject is clear, e.g. ['pirate', 'treasure']. Not style words like 'elegant'. |
| `weight` | string: thin \| light \| regular \| bold \| black | Stroke weight, when it matters. |
| `width` | string: narrow \| normal \| wide | Letter width, when it matters. |
| `contrast` | string: low \| high | Difference between thick and thin strokes. |
| `corners` | string: round | Soft rounded stroke ends. |
| `shape` | string: round \| square | Circular or boxy letters. |
| `serif` | boolean | With or without serifs. Leave out for scripts and decorative fonts. |
| `monospace` | boolean | Every letter equally wide (code, typewriter). |
| `langs` | array of string | Scripts the font must support, ALL of them. latin-ext covers Polish, Czech, Turkish and similar; ukrainian is Cyrillic with all Ukrainian letters. One of: latin, latin-ext, cyrillic, ukrainian, greek, vietnamese, arabic, hebrew, devanagari, bengali, tamil, telugu, thai, khmer, korean, japanese, chinese. |
| `styles_min` | integer | At least this many styles in the family. |
| `italic` | boolean | An italic must be included. |
| `variable` | boolean | Only variable fonts. |
| `caps_only` | boolean | Only fonts with capital letters in place of lowercase. |
| `outline` | boolean | Only fonts drawn as an outline. |
| `license` | string: open | 'open' keeps only open licenses (OFL, Apache, MIT, public domain…). Use it for commercial work. |
| `source` | string: google-fonts | Only fonts that are also on Google Fonts. |
| `like` | string | Slug or exact name of a family to resemble, e.g. 'futura'. Add other parameters to say how the result should differ. |
| `limit` | integer | Number of fonts (default 10). |

#### `find_similar_fonts`

Find font families that look like a given one: same letter shapes and weight, closest first. Use it to replace a paid or personal-use font with an open one (license: "open"), or to find a look-alike that supports another script (langs: ["ukrainian"]). Each result has its license and a short description of its look.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `slug` **(required)** | string | Family slug to compare with, e.g. 'futura'. Find it with search_fonts. |
| `license` | string: open | 'open' keeps only fonts under open licenses (OFL, Apache, MIT, public domain…). Most of the catalog is free for personal use only. |
| `langs` | array of string | Scripts the font must support, ALL of them. One of: latin, latin-ext, cyrillic, ukrainian, greek, vietnamese, arabic, hebrew, devanagari, bengali, tamil, telugu, thai, khmer, korean, japanese, chinese. |
| `limit` | integer | Number of fonts (default 10). |

#### `recognize_font`

Identify which font is used in an image. Powered by our OWN CNN embedding model, trained on the jinero font catalog — it matches fonts by visual shape/style, so it needs NO OCR and NO text (works for Latin and Cyrillic). Send a tight crop of one line of text as either image_url (public URL) or image_base64 (base64/data-URI, e.g. a local screenshot). The image is processed in memory and deleted immediately — never stored. Returns the most visually similar font families with scores. Typically 0.3-1.7 s (an OCR-assisted rerank of top candidates engages when retrieval is uncertain). Rate limit: 5 calls/min per IP (model inference is compute-heavy).

*read-only · idempotent · fetches external URLs*

| Parameter | Type | Description |
|---|---|---|
| `image_url` | string | Public URL of an image — a tight crop of one line of text. Provide either this or image_base64. Recognition is by visual shape (no OCR/text needed); Latin & Cyrillic supported. |
| `image_base64` | string | Base64-encoded image (raw base64 or a data:image/...;base64 URI), max 8 MB decoded — use this to send a local file/screenshot without hosting it. Provide either this or image_url. |
| `top_k` | integer | Number of font matches to return (3–20, default 8). |

#### `get_font`

Get everything about one font family by slug: how it looks (kind, mood, weight, contrast, width in words), styles, weights, axes, license, supported scripts and CSS/file/download URLs. If `seller` is set, the font is sold by its designer: send the user there.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `slug` **(required)** | string | Family slug, e.g. 'inter', 'playfair-display'. |

#### `get_font_files`

List every font file (weight/italic/format + direct woff2/ttf URL) for a family — handy for building custom @font-face rules.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `slug` **(required)** | string | Family slug, e.g. 'inter'. |

#### `get_fonts_css`

Generate ready-to-use @font-face CSS for a family spec (Google-Fonts-compatible), e.g. "inter:wght@400,700" or a variable range "inter:wght@300..900". Returns CSS text.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `family` **(required)** | string | Family spec, e.g. "inter:wght@400,700" or "inter:wght@300..900". |
| `display` | string: swap \| auto \| block \| fallback \| optional | font-display value (default swap). |

#### `get_font_download_url`

Return the ZIP download URL for a font family (all styles + a ready fonts.css). Does NOT download. download_url needs the user's API token (Authorization: Bearer …); without a token give the user page_url — the font page with a download button. Paid fonts have no download_url: page_url then leads to the designer's site.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `slug` **(required)** | string | Family slug, e.g. 'inter'. |

### Icons

#### `search_icons`

Search 260,000 SVG icons from 175 packs (Lucide, Tabler, Phosphor, Material Symbols, Heroicons, Font Awesome, brand logos, flags, emoji), best match first. Two ways to call it: `query` finds one icon across packs; `queries` (e.g. ["home","search","cart","user"]) returns packs that have ALL of them in one matching style, so an interface looks consistent. Then pass the ids to get_icon_svg. Every pack comes with its license; packs with an unknown or non-commercial license are left out unless you name the pack. Brand logos remain trademarks of their owners.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `query` | string | What one icon shows, in plain English: "shopping cart", "log out", "github". Searches names, synonyms and the look of the icon. |
| `queries` | array of string | Several icons for one interface, up to 12 short English names. Returns the packs that cover them best. Use instead of `query`. |
| `package` | string | Only this pack: a slug from an earlier result or a usual name such as lucide, tabler, phosphor, heroicons, mdi. |
| `style` | string: outline \| fill \| duotone \| color | outline and fill are single-color and take the text color; color means multicolor. |
| `kind` | string: ui \| logo \| flag \| emoji \| illustration | Type of pack. Use logo for company brands, flag for countries. |
| `license` | string: permissive | permissive: only MIT, Apache, ISC, CC0 and similar packs that need no visible credit to the author. |
| `limit` | integer | Number of icons (default 12), or of packs when `queries` is used (default 3). |

#### `get_icon_svg`

Get the SVG code of up to 20 icons at once, by ids from search_icons. The code has a viewBox but no width or height, so set the size in CSS or attributes. Single-color icons use currentColor and take the color of the text around them. The answer also lists the license of every pack: when credit_required is true, credit the author where the icon is used.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `ids` **(required)** | array of integer | Icon ids from search_icons, 1 to 20. |

### Colors

#### `check_contrast`

Check the WCAG contrast ratio between a foreground and background color, with AA/AAA pass/fail for normal and large text.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `fg` **(required)** | string | Foreground color (hex, rgb(), or hsl()). |
| `bg` **(required)** | string | Background color (hex, rgb(), or hsl()). |

#### `get_color_shades`

Generate tints and shades for a base color (lighter/darker steps) with hex values.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `hex` **(required)** | string | Base color in hex, rgb(), or hsl(). |
| `step` | string: 5 \| 10 \| 20 \| 25 | Step percentage (default 10). |
| `limit` | integer | Cap on tints/shades (default fills to ~100%). |

#### `name_color`

Get the closest human-readable name for one or more colors. Pass a single hex or several comma-separated (e.g. "#3b82f6,#000,#ff7f50"); returns each input with its nearest color name, the reference hex, an exact-match flag and the perceptual distance.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `hex` **(required)** | string | A hex color, or several comma-separated (e.g. "#3b82f6,#000,#ff7f50"). Up to 100 at once. |

#### `extract_colors`

Extract a dominant-color palette from an image. Send either a public image_url or image_base64 (base64/data-URI, e.g. a local screenshot). The image is processed in memory and never stored. Each color comes back with its hex, rgb, hsl, share of the image, and the closest human color name — a named palette in one call.

*read-only · idempotent · fetches external URLs*

| Parameter | Type | Description |
|---|---|---|
| `image_url` | string | Public URL of the image to pull the palette from. Provide either this or image_base64. |
| `image_base64` | string | Base64-encoded image (raw base64 or a data:image/...;base64 URI), max 10 MB decoded — use this to send a local file/screenshot without hosting it. Provide either this or image_url. |
| `count` | integer | How many colors to return (2–16, default 8). |
| `mode` | string | Palette mode: "balanced" (default), "vibrant", or "muted". |

### Palettes

#### `search_palettes`

Search the color-palette catalog by name, tone, temperature, mood, harmony, exact color count and tags. Returns a paginated list.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `name` | string | Fuzzy name match. |
| `tone` | string: light \| dark \| mixed | Overall tone. |
| `temperature` | string: warm \| cool \| neutral | Color temperature. |
| `mood` | string | e.g. pastel, muted, earthy, vibrant, monochrome. |
| `harmony` | string | e.g. analogous, complementary, triadic, monochromatic, split-complementary, tetradic. |
| `color_count` | integer | Exact number of colors. |
| `tags` | array | Tag slugs — ALL must match (AND). |
| `order` | string: newest \| popular \| name | Sort order (default newest). |
| `per_page` | integer | Results per page (default 24). |
| `page` | integer | Page number. |

#### `get_palette`

Get one color palette by id: its colors (hex), name/derived title, mood, harmony, temperature and tags.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `id` **(required)** | integer | Palette id. |

### Code

#### `minify_code`

Minify or beautify JS, CSS, HTML, SVG, JSON or XML text. Set type=auto to sniff the language. The code is only parsed and re-printed — never executed and never stored.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `code` **(required)** | string | Source code to transform. |
| `type` **(required)** | string: js \| css \| html \| svg \| json \| xml \| auto | Source language, or 'auto' to sniff. |
| `mode` | string: minify \| beautify | Default minify. |
| `keep_license` | boolean | Preserve /*! ... */ license comments when minifying. |

#### `detect_code`

Detect the language/format of a code snippet. Static analysis only — the snippet is never executed and never stored.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `code` **(required)** | string | Snippet to inspect. Max 200,000 chars. |

#### `convert_code`

Convert code between text formats (e.g. JSON↔YAML, CSS↔SCSS). Pure text transformation: the source is parsed and re-serialized, never executed and never stored. Use list_code_converters for valid from/to ids and per-converter options.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `code` **(required)** | string | Source code to convert. |
| `from` **(required)** | string | Source format id (see list_code_converters). |
| `to` **(required)** | string | Target format id. |
| `options` | object | Per-converter options (see optionsSchema in list_code_converters). |

#### `list_code_converters`

List available code converters with their from/to ids and per-converter option schemas.

*read-only · idempotent*

_No parameters._

### SVG

#### `optimize_svg`

Optimize/clean SVG markup (SVGO). Pure markup transformation — nothing is executed or stored. Returns minified SVG plus before/after sizes.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `svg` **(required)** | string | SVG source. Max 500,000 chars. |
| `preset` | string: safe \| balanced \| aggressive | Optimization preset (default balanced). |

#### `svg_to_datauri`

Encode an SVG (or fetched image) as a CSS-ready data: URI. Provide either raw svg or a url.

*read-only · idempotent · fetches external URLs*

| Parameter | Type | Description |
|---|---|---|
| `svg` | string | Raw SVG markup. Mutually exclusive with url. |
| `url` | string | Public image URL the server will fetch. |
| `encoding` | string: utf8 \| base64 | Defaults: utf8 for SVG, base64 for raster. |
| `quotes` | string: single \| double | Quote style for the data URI (default double). |

#### `list_svg_presets`

List the available SVG optimization presets and what each one does.

*read-only · idempotent*

_No parameters._

### Dev

#### `list_scss_mixins`

List the SCSS mixin catalog (id, title, short description), optionally filtered by group or search.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `group` | string | e.g. Bootstrap, Project, Pattern, Placeholder. |
| `search` | string | Fuzzy substring across id/title/short/desc. |
| `fields` | string: summary \| full | Detail level (default summary). |

#### `get_scss_mixin`

Get one SCSS mixin by id: full source, parameters and usage example.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `id` **(required)** | string | Mixin id (kebab-case), e.g. 'centerer', 'media-breakpoint-up'. |

#### `generate_clamp`

Calculate a fluid CSS clamp() expression for responsive sizing between two viewport widths. Pure calculation — returns a CSS snippet, writes and stores nothing.

*read-only · idempotent*

| Parameter | Type | Description |
|---|---|---|
| `min_fs` **(required)** | number | Minimum size in px. |
| `max_fs` **(required)** | number | Maximum size in px. |
| `min_vw` | number | Viewport width at min_fs (default 320). |
| `max_vw` | number | Viewport width at max_fs (default 1440). |
| `unit` | string: px \| rem \| both | Output unit (default rem). |
| `root` | number | Root font-size in px for rem conversion (default 16). |

## About

Built and operated by [jinero.online](https://jinero.online) — free design tools for fonts, icons, colors and code. The MCP server is a thin wrapper over the same [public REST API](https://jinero.online/dev/api): one contract, identical behavior.

This repository holds the public documentation and examples for the server. Issues and feature requests for the tools are welcome here.
