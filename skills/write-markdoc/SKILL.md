---
name: write-markdoc
metadata:
  version: "1.8"
description: >-
  Write, author, edit, and format DeveloperHub documentation pages in the correct
  Markdoc syntax. Use whenever a task involves creating or editing a DeveloperHub
  docs page; writing page frontmatter; inserting or formatting a callout, code
  block, table, image, tabs, accordion, cards, video, badge, icon, or any other
  Markdoc block or inline tag; or when you need the exact syntax, attributes,
  defaults, or allowed values for a DeveloperHub Markdoc tag; or when working
  through the DeveloperHub Editor MCP server to add an image from this machine, or
  to create, change, publish or unpublish an API reference.
---

# Writing DeveloperHub Markdoc

DeveloperHub pages are authored in **Markdoc**, a superset of Markdown with a set
of typed custom tags. The same format is used when editing a page through the
editor, an API/AI edit, or a Git-synced repository: what you write is parsed into
the editor's document model, and what the editor produces is serialised back to
this exact syntax. Getting the shape right keeps that round-trip **lossless**:
emit a non-canonical shape and the edit churns on the first save or silently drops
content.

This skill is the ground truth for the syntax. For the full per-tag reference
(every attribute, default, and allowed value), read
[`references/blocks.md`](references/blocks.md).

## Core dialect rules

These hold for every tag. Break one and the round-trip breaks.

1. **Block tags sit on their own lines.** The open tag, the body, and the close
   tag are each on separate lines. Content on the same line as `{% tag %}`
   silently downgrades the tag to a plain paragraph.
   ```markdoc
   {% callout title="Note" %}
   Body goes here.
   {% /callout %}
   ```
2. **Inline tags are self-closing:** `{% icon classes="fas fa-star" /%}`.
3. **Booleans are bare, never quoted.** `open=true`, `showLineNumbers=false`. A
   quoted boolean (`open="false"`) becomes the truthy *string* `"false"` and
   silently inverts the setting.
4. **Numbers are bare too:** `width=357`, `colspan=2`. Strings are quoted:
   `title="Warning"`.
5. **Omit any attribute that equals its default.** The serialiser drops them, so
   adding them back only makes diffs noisier. The defaults are listed per tag in
   `references/blocks.md`. It is never *wrong* to include one; just match the
   surrounding page.
6. **Internal links carry real text:** `[Getting started](/support-center/start)`.
   A text-less link round-trips to nothing.
7. **Asset references stay verbatim.** An image `url="asset:zvlxyph4f37t"` is kept
   as-is; never resolve it to a URL. (Full `https://uploads.developerhub.io/…`
   URLs are also valid; use whichever the surrounding pages use.) To add an image
   file from this machine while editing through the DeveloperHub Editor MCP
   server, upload it with its `upload_image` tool and use the `asset:<id>` it
   returns. An image already on the web needs no upload: use its address as the
   `url`. In a Git-synced repository, images are files instead (see
   [`organize-docs-repo`](../organize-docs-repo/SKILL.md)).
8. **Reserve `#` (H1) for the page title.** Body headings start at `##`.

## API references through the Editor MCP server

**Only when you edit through the DeveloperHub Editor MCP server.** In a Git-synced
repository these tools play no part: an API reference there is a spec file under
`refs/`, and it changes by commit like any other file (see
[`organize-docs-repo`](../organize-docs-repo/SKILL.md)).

An API reference is not a page. DeveloperHub builds it from an OpenAPI (or Swagger
2.0) spec, so it has its own tools:

| Tool | Does |
|---|---|
| `create_api_reference` | Creates a reference in a version from a spec. It starts as a draft readers do not see. |
| `edit_api_reference` | Replaces the spec of a reference that exists. Saved as its draft; readers keep the published spec. |
| `publish_api_reference` | Makes the draft live, and shows the reference to readers if it was hidden. |
| `unpublish_api_reference` | Hides the reference from readers. Its spec and draft stay. |

`list_api_references` gives the IDs. Creating one whose title the version already has
is refused: edit that one instead. Publish or unpublish only when asked to.

To send a spec file from this machine to `create_api_reference` or
`edit_api_reference`:

1. Call the tool with no spec. It returns an upload link, valid for 10 minutes.
2. Upload the file to that link with an HTTP PUT of its raw bytes (the result has a
   `curl` example). The file goes to DeveloperHub's storage on Amazon S3, at most
   8 MB.
3. Call the same tool again with the `upload_id` it gave you.

A small spec can go as text in `spec` instead. Either way the spec must be one file:
a `$ref` may point only inside it.

## Standard Markdown

Plain Markdown works and is preferred wherever a custom tag is not needed:

- Headings `##` … `######`
- `**bold**`, `*italic*`, `~~strikethrough~~`, `` `inline code` ``
- `[links](/support-center/slug)`: root-relative for internal links
- Bullet (`-`) and ordered (`1.`) lists, including nested
- `> blockquote`
- `---` horizontal rule
- A trailing `\` at the end of a line (hard line break)
- Fenced code blocks (see the reference)

Two things have no Markdown equivalent, so they are tags:

- **Underline:** `{% u %}underlined{% /u %}`
- **A link whose URL contains spaces, parentheses, or angle brackets:**
  `{% link href="https://x.com/a (b)" %}text{% /link %}`

## The blocks at a glance

| Tag | Form | Purpose |
|---|---|---|
| `callout` | block | Coloured note / warning box |
| `code` + fences | block | Multi-language code tabs |
| ` ```lang ` fence | fence | A single code block |
| `code-steps` | block | Stepped code walkthrough |
| `table` / `row` / `cell` | block | Rich table (spans, alignment, backgrounds, pinned header, searchable columns) |
| `image` | block | Image, with optional caption |
| `video` | block | Embedded / raw video |
| `tabs` / `tab` | block | Tabbed content |
| `accordion-group` / `accordion` | block | Collapsible sections |
| `cards` / `card` | block | Card grid or list |
| `conditional` | block | Audience-gated content |
| `html` | block | Raw custom HTML |
| `github-code` | block | Code pulled live from a GitHub URL |
| `index-list` | block | Auto index of child pages |
| `synced` | block | Reusable synced block, by id, with its own variable values |
| `badge` | inline | Small coloured label |
| `key` | inline | Keyboard key |
| `icon` | inline | Font Awesome icon (names: [`fontawesome-icons.md`](../organize-docs-repo/references/fontawesome-icons.md)) |
| `glossary` | inline | Glossary term |
| `inline-image` | inline | Inline image |
| `%name%` | inline | Variable placeholder |

## Cheat sheet

One of (almost) every block. Full attribute lists in
[`references/blocks.md`](references/blocks.md).

````markdoc
## A heading

A paragraph with **bold**, *italic*, and a [link](/support-center/blocks).

{% callout type="warning" title="Heads up" %}
A coloured note box. `type` is one of info, warning, success, error.
{% /callout %}

{% code %}
```php {% title="PHP" %}
echo 'first tab';
```

```javascript {% title="JS" %}
console.log('second tab');
```
{% /code %}

```js {% showLineNumbers=true title="Example" %}
const ready = true;
```

{% table layout="auto" %}
{% row %}
{% cell header=true %}
Header
{% /cell %}
{% cell header=true %}
Header
{% /cell %}
{% /row %}
{% row %}
{% cell %}
Cell
{% /cell %}
{% cell %}
Cell
{% /cell %}
{% /row %}
{% /table %}

{% image url="asset:zvlxyph4f37t" width=357 %}
Optional caption.
{% /image %}

{% video provider="raw" videoId="https://uploads.developerhub.io/example.mp4" /%}

{% tabs %}
{% tab title="Android" %}
Android content.
{% /tab %}
{% tab title="iOS" %}
iOS content.
{% /tab %}
{% /tabs %}

{% accordion-group %}
{% accordion title="Getting started" open=true %}
Collapsible content. Add `open=true` to expand it on load.
{% /accordion %}
{% accordion title="Advanced" %}
Second section.
{% /accordion %}
{% /accordion-group %}

{% cards %}
{% card title="Card 1" text="Description" link="/support-center/videos" /%}
{% card title="Card 2" text="Description" link="/support-center/callouts" /%}
{% /cards %}

{% conditional audience="enterprise" %}
Shown only to the enterprise audience.
{% /conditional %}

{% github-code url="https://github.com/acme/repo/blob/main/Makefile" /%}

{% index-list /%}

{% synced id="open-block-menu" /%}

{% html %}
<div style="background:red; height:50px">Custom widget</div>
{% /html %}

---

Inline: %product% and {% glossary term="coding" /%} and
{% badge text="Done" type="success" /%} and {% icon classes="fas fa-adjust" /%}
and {% key key="F1" /%} and {% inline-image url="asset:02grc2jqacve" width=14 /%}.
````

## When to use which block

| You want to… | Use | Not |
|---|---|---|
| Highlight a note, tip, or warning | `callout` (`type=`) | bold text |
| Show the same code in several languages | `code` with fenced tabs | one fence with mixed code |
| Walk through code step by step | `code-steps` | a numbered list of fences |
| A plain table | a GFM pipe table | `{% table %}` markup (pipes are canonical for plain tables) |
| A table with spans, cell colours, widths, mixed alignment, a pinned header row, or a column readers can search | `table` / `row` / `cell` | a pipe table (it cannot express these) |
| Group alternative content the reader switches between | `tabs` / `tab` | headings |
| Collapse optional / long detail | `accordion-group` / `accordion` | `tabs` |
| A grid of navigation links | `cards` / `card` | a bullet list of links |
| Content for one audience only | `conditional` (`audience=`) | duplicating the page |
| A reusable snippet shared across pages | `synced` (`id=`) | copy-paste |

## Round-trip gotchas

These follow from the two-way sync. Ignoring them drops or mangles content on the
next save.

- **Keep block open/close tags on their own lines** (rule 1). This is the most
  common mistake.
- **A plain pipe table is canonical and stays a pipe table.** The `{% table %}`
  form appears only when the table uses something pipes cannot express (spans,
  cell backgrounds, column widths, mixed alignment, multi-block cells, the
  `auto` layout, `stickyHeader=true`, a `searchable=true` header cell); such a
  table comes back expanded into `row` / `cell` markup. All of these are opt-in:
  a table without them is written exactly as before.
- **Multi-language code is `{% code %}` wrapping bare fences**, each annotated with
  `{% title="…" %}`. There is **no** `{% tab %}` inside `{% code %}`; that tag is
  only for generic content tabs.
- **Line-number / wrap settings ride on the `{% code %}` open tag**, once, shared
  by every tab, not per fence.
- **Accordions collapse by default.** Add a bare `open=true` to expand one on load.
- **An intentionally empty paragraph** serialises as `{% p /%}`. You rarely write
  this by hand.
- **Custom HTML is best kept to a single logical line.** Multi-line *indented* HTML
  in `{% html %}` can lose its indentation on round-trip.
- **Keep `variables=` on every `{% synced %}` tag** exactly as you found it
  unless asked to change a value. It holds that placement's values for the
  block's variables (the same block placed twice can have different ones);
  dropping it puts that placement back on the block's defaults.
- **`conditional audience="…"` must name a real project audience.** Omit the
  attribute for public / all-audiences content.
- **Never invent a tag.** An unrecognised `{% tag %}` renders as nothing, and the
  sync check flags it (`unknown_tag`).
- **Never link to `app.developerhub.io`.** That is the editor, not the docs;
  readers cannot follow it. Link the published page instead.

## Page frontmatter

A page stored as a `.md` file (a Git-synced repo, or an export) opens with a YAML
`--- … ---` block, then a blank line, then the Markdoc body. The field set is
**fixed** (the same keys on every page, not project-specific), so keep the block
intact and edit the values in place; put the Markdoc body after it.

```yaml
---
type: page
title: Getting started
listed: true
slug: getting-started
description:
index_title: Getting started
hidden:
keywords:
tags:
---
```

| Field | Meaning |
|---|---|
| `type` | `page` for a content page. An index entry may instead be `category`, `label`, `separator`, or `link`; those carry fewer fields (`category`/`label` → `type` + `title`; `separator` → `type`; `link` → `type` + `title` + `url`). |
| `title` | The page title (its `#` H1). |
| `listed` | `true` / `false`: whether the page appears in navigation. Defaults to `true` when omitted. |
| `slug` | URL slug. For a Git-synced page the file path *is* the slug, so this field is informational; renaming the file is what changes the URL. |
| `description` | Meta / SEO description. Left empty when unset. |
| `index_title` | Overrides the title shown in the sidebar / index; falls back to `title`. |
| `hidden` | `true` / `false`: hide the page from the auto-generated index. Defaults to `false`. |
| `keywords` | Comma-separated search keywords. |
| `tags` | Comma-separated page tags. |
| `audience` | Present only on an audience-gated page: the audience id it is shown to. Omit for public pages. In a Git repo this key appears when the page is gated. To un-gate a page, set the value to empty rather than deleting the line (an absent key leaves the current audience in place), and note that an id matching no project audience hides the page from every reader. |

**Write the values bare, never quoted.** Despite the `---` fences this block is not
parsed as YAML but line by line on fixed keys, so a single-quoted value keeps its
quotes: `title: 'Setup'` gives the title `'Setup'`. A colon needs no escaping either,
since everything after the first `title:` is the title.

**Preserve every key, even when its value is empty**: the format writes them all.
Keep the block within 15 lines: sync reads at most 15 frontmatter lines and
ignores keys past that. This skill covers the body; leave the frontmatter block in
place and change only the values you mean to change.

A **changelog post** is not a page: it carries its own three-key block (`title`,
`date`, `published`) and none of the fields above. Its body is this same Markdoc,
but link to a docs page from a post with the site path (`/guide/installation`),
never a relative `.md` path. See
[`organize-docs-repo`](../organize-docs-repo/SKILL.md) for the post file format.

Note the `slug` field differs by source: a zip/editor export includes `slug`, but a
**Git-synced page has no `slug:` key** because the file path *is* the slug. For the
repository layout around the page (folders, `_nav.yaml`, settings, images, and API
reference specs), see the
[`organize-docs-repo`](../organize-docs-repo/SKILL.md) skill.
