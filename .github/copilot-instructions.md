# Project Guidelines

## Architecture
- This repository is a static export of the Confluence space at `policies/MGPOL`.
- Primary artifacts are exported HTML pages, shared styling in `policies/MGPOL/styles/site.css`, and page-specific attachments under `policies/MGPOL/attachments/<page-id>/`.
- Treat the exported HTML as the working artifact in this repo. Do not assume there is a source template, site generator, or application code behind it.

## Build and Test
- There is no package manager, build step, or automated test suite in this workspace.
- After content edits, validate by checking the affected HTML for broken relative links, attachment paths, and obvious markup mistakes.
- Do not invent setup or lint commands unless the user explicitly asks for new tooling.

## Conventions
- Preserve the Confluence export structure and file naming. Policy pages use names like `Policy-Name_<page-id>.html`; some pages use only the numeric Confluence page ID.
- Keep relative links consistent with the current export layout, especially links to `index.html`, sibling policy pages, `styles/site.css`, and attachment folders.
- Make minimal edits inside exported HTML. Avoid broad reformatting, templating, or cleanup passes that would create noisy diffs across generated markup.
- Keep attachments grouped by Confluence page ID under `policies/MGPOL/attachments/`.

## Gotchas
- `policies/MGPOL/styles/site.css` contains Confluence/AUI stylesheet content with Less-style variables and imports. Treat it as an exported asset, not as validated standalone CSS to refactor or compile unless the user asks.
- `README.md` is currently empty. Do not rely on it for workflow or architecture guidance.
- `.gitignore` currently contains `policies`, so newly added files under that tree may require explicit attention if the user asks to track them.