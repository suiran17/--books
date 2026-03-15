# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static content catalog** of e-books (电子书总目录), not a software project. It contains:

- `README.wiki` — A large wiki-markup document (~3800 lines) cataloging hundreds of e-books across categories (politics, technology, science, history, etc.), with download links (BT Sync / Resilio Sync keys and OneDrive links).
- `LICENSE` — CC0 1.0 Universal (public domain).

### Key facts

- **No code, no dependencies, no build system, no tests, no linting, no application to run.**
- The only "development" workflow is editing `README.wiki` (Google Code wiki format) and committing via git.
- There are no package managers, no `package.json`, no `Makefile`, no Docker configuration, no CI/CD pipeline.
- The wiki format uses `= heading =` for sections, `* bullet` for lists, `[url label]` for links, and `<h1>`/`<h2>`/`<h3>` HTML tags for headings.
- Contributions involve adding/updating book entries in the appropriate category section of `README.wiki`.
