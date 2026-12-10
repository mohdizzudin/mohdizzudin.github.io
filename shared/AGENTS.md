# Shared folder — agent rules

GitHub Pages for `mohdizzudin.github.io`. Public URL pattern:

`https://mohdizzudin.github.io/shared/{filename}.html`

## Index is manual (must stay in sync)

`shared/index.html` is a **hardcoded** file list. It does **not** auto-discover the folder.

### When creating a new shareable page

1. Write the page as `shared/{slug}.html` (short lowercase slug with hyphens).
2. **Always update `shared/index.html` in the same change** so the new file appears in the list.
3. Skip listing `index.html` itself and this `AGENTS.md`.
4. Use the same `.file-item` pattern as existing entries (icon, filename, short description, optional badge).
5. Do not remove or rewrite unrelated list entries unless the user asks.

### When renaming or removing a shareable page

- Update or remove the matching link in `shared/index.html` in the same change.

### Deploy

- Commit and push to `master` only when the user clearly asks to deploy, publish, push, or share.
- After push, reply with the live page URL and confirm it is linked from `https://mohdizzudin.github.io/shared/`.

## Do not

- Leave a new `shared/*.html` unlisted in `index.html`.
- Rely on directory listing or client-side folder scans (Pages is static; the index must be edited).
