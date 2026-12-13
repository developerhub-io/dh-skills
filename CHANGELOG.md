# Changelog

Every release of `@developerhub/dh-skills`. Each one is tagged `vX.Y.Z` in
[developerhub-io/dh-skills](https://github.com/developerhub-io/dh-skills/releases) and
published to [npm](https://www.npmjs.com/package/@developerhub/dh-skills) under the same
version, unless its entry says otherwise.

## 1.9.2 (2026-12-13)

- `write-markdoc` covers the DeveloperHub Editor MCP server's three new API reference
  tools: `create_api_reference`, `publish_api_reference` and `unpublish_api_reference`.
  A new reference starts as a draft that readers do not see until it is published.
- It also covers sending an OpenAPI spec file from your machine, to create a reference
  or, with `edit_api_reference`, to replace the spec of one that exists. Your agent
  uploads the file with a command it runs, such as `curl`, to DeveloperHub's storage on
  Amazon S3.
- These tools are only for editing through the Editor MCP server. Nothing changes for
  docs kept as files in a Git-synced repository, where a spec is still a file in
  `refs/`. `write-markdoc` and `organize-docs-repo` both say so.

## 1.9.0 (2026-12-03)

- `write-markdoc` covers adding an image file from your machine while Claude edits
  through the DeveloperHub Editor MCP server: Claude uploads it with the server's
  `upload_image` tool and shows it on the page by the `asset:` reference it gets back.
  An image already on the web needs no upload: the page shows it by its address.
- The README says where such an image goes: Claude uploads the file with a command it
  runs, such as `curl`, to DeveloperHub's storage on Amazon S3, and it is added to the
  project's Image Library.

## 1.8.1 (2026-11-21)

- `organize-docs-repo` and `migrate-docs` follow Git Sync's rule for empty folders: a
  documentation folder holding its `_settings.yaml` or `_nav.yaml`, or a version folder
  holding its `_settings.yaml`, exists even with nothing else in it. Deleting a
  documentation's last page leaves the documentation in place; deleting the folder
  deletes it (restorable for 30 days).
- The migration validator reports such folders as created empty instead of not created,
  and counts them.
- The validator no longer calls a documentation listed in the version's
  `documentations:` unknown when its folder is empty, reads a folder holding both the
  current and the legacy settings or nav file as current, gives an empty
  documentation's empty `_nav.yaml` no `nav_empty` warning, and counts only the
  versions it creates.

## 1.8.0 (2026-11-18)

- Installing the Claude Code plugin connects Claude to the
  [DeveloperHub Editor MCP server](https://docs.developerhub.io/support-center/editor-mcp-server),
  so Claude can find, write, publish and check pages in your projects.
- The migration validator runs from npm as the `check-migration` command
  (`npx -y -p @developerhub/dh-skills@1.8.0 check-migration <folder>`). The skill uses a
  local copy when there is one, and falls back to checks by hand when there is no Node
  or no network.
- This repository no longer carries the validator script or `package.json`; both ship
  in the npm package only.

## 1.7.4 (2026-11-13)

- The plugin listing links the privacy policy, terms of service and documentation.
- Claude Code plugin only; not published to npm.

## 1.7.3 (2026-11-13)

- Renamed variables in the migration validator that a plugin directory scanner read as
  a credential. The validator's output is unchanged.
- Claude Code plugin only; not published to npm.

## 1.7.2 (2026-11-13)

- Renamed sample names that a plugin directory scanner mistook for a credential or for
  the plugin's own icon. No change to what the skills teach.
- Claude Code plugin only; not published to npm.

## 1.7.1 (2026-11-13)

- The plugin has the DeveloperHub icon and display name in plugin directory listings.
- The README says what the plugin runs and what it sends.
- Claude Code plugin only; not published to npm.

## 1.7.0 (2026-11-12)

- New `migrate-docs` skill: moves docs from any tool (Docusaurus, MkDocs, Sphinx,
  GitBook, Mintlify, ReadMe, VitePress, Starlight, Hugo and more), a docs folder in a
  monorepo, an export or a live site into a folder DeveloperHub imports with GitHub
  Sync. It asks before structural choices, carries over the logo, favicon, colours and
  top links, and checks the result with a bundled validator.
- `organize-docs-repo` covers the reader's look as files (`_theme/` logo, favicon,
  custom CSS, HEAD tags and footer; `settings:` and `navigation:` in the project
  settings), two-space YAML everywhere, and `locale` codes.
- `write-markdoc` corrects how variables behave in code: a defined `%name%` is replaced
  inside code blocks, not inside inline code.

## 1.6.0 (2026-10-27)

- `write-markdoc` covers searchable table columns:
  `{% cell header=true searchable=true %}` on a header cell in the first row.

## 1.5.0 (2026-10-14)

- `write-markdoc` covers synced block variables: `variables=` on a page's
  `{% synced %}` tag, and the block file's `variables:` with `{% $name %}` in text and
  `%name%` in code.
- `organize-docs-repo` covers `_synced-blocks/`: the file shape, its frontmatter, and
  what renaming or deleting a block does.
- Corrected when the sync quotes a YAML value: only one with a space or one YAML would
  read as something other than text.

## 1.4.0 (2026-08-06)

- Navigation and settings examples match the YAML Git Sync writes back, so agent-written
  files no longer come back reformatted: which values to quote, and the indentation.

## 1.3.0 (2026-08-06)

- `references/fontawesome-icons.md` lists every icon name a sidebar entry or an
  `{% icon %}` tag can use (FontAwesome 7 Free, 2157 names).

## 1.2.2 (2026-08-06)

- `organize-docs-repo` covers sidebar icons in `_nav.yaml`: a FontAwesome name or an
  image URL on a page, category, label or link.

## 1.2.1 (2026-08-04)

- This repository is a Claude Code plugin marketplace, the one install that updates
  itself: `/plugin marketplace add developerhub-io/dh-skills`, then
  `/plugin install dh-skills@developerhub`.

## 1.2.0 (2026-08-04)

- `organize-docs-repo` covers changelogs in a synced repo: the `changelogs/` folder,
  post files and their frontmatter, settings, and the pull request check findings for
  them.

## 1.1.0 (2026-07-22)

- New `organize-docs-repo` skill: the folder layout of a Git-synced repo, `_nav.yaml`
  navigation, settings files, assets, API reference specs and the pull request sync
  check.
- `write-markdoc` corrections: plain pipe tables are the canonical table form, and an
  undefined `%name%` renders empty on the published page.

## 1.0.2 (2026-07-13)

- `write-markdoc` documents page frontmatter: the fixed set of keys every page carries.

## 1.0.1 (2026-07-13)

- Republished with no change to the skill.

## 1.0.0 (2026-07-13)

- First release: the `write-markdoc` skill, with the exact syntax for every
  DeveloperHub Markdoc block and inline mark.
