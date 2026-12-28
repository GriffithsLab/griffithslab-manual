# Companion Private Repository Contract (`griffithslab-manual-internal`)

This public repository (`griffithslab-manual`) hosts all public-facing pages of **The Griffiths Lab Manual**. Sensitive or internal-only documentation lives in a companion private repository and is overlaid at build time during CI.

> **Important:** Never commit pages marked `visibility: internal` (or any internal credentials, private links, or restricted lab details) to this public repository.

## Repository Mirroring Contract

- **Private repository:** `GriffithsLab/griffithslab-manual-internal`
- **Folder structure:** Mirrors the exact same `docs/` directory layout as this repository (no numeric prefixes):
  - `docs/culture/`
  - `docs/roles-and-expectations/`
  - `docs/onboarding/`
  - `docs/workflows/`
  - `docs/research/`
  - `docs/rhythms/`
  - `docs/for-applicants/`
  - `docs/contributing/`
- **Page format:** Internal-only `.md` pages use the same page template (`docs/_templates/page-template.md`) with `visibility: internal` set in their YAML frontmatter:
  ```yaml
  ---
  title: "Page Title"
  description: "One-sentence summary of what this page covers."
  tags: []
  visibility: internal
  ---
  ```

## CI Build & Publishing Pipeline

During CI builds, public and internal documentation are combined into a single deployed site while keeping internal pages password-protected and excluded from public LLM/search exports:

1. **Generate public LLM exports:** `llms.txt` and `llms-full.txt` are generated strictly from the public `docs/` files *before* merging any internal content.
2. **Overlay internal docs:** `griffithslab-manual-internal` is cloned into `./internal/` (gitignored) and its `docs/` files are overlaid into `docs/`.
3. **Build unified site:** `myst build --html` builds the combined MyST Markdown site.
4. **Encrypt internal outputs & strip from search:** A post-build step encrypts the generated HTML outputs for all `visibility: internal` pages using **StatiCrypt** with a shared password secret (`MANUAL_PASSWORD`), and strips those entries from the public search index.
