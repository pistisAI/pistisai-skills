# French-first vs English-first

**Rule:** PistisAI core is English-first; IAClé's *public face* is French-first. The question is never "which company is this for" but **who reads it**: a client or the public in a market where people may not read English gets French; every dev artifact stays English whoever it is about.

## When it matters

- **Interface strings and labels:** English source, translated for IAClé.
- **Public IAClé documentation** (README, website copy, client-facing guides): French.
- **Internal and dev documentation, issues, PRs, commit messages, handoff briefs:** English, even when the work is IAClé work and the reader speaks French. `iacle-solutions/iacle-app` is a dev repo: its issues and PRs are English.
- **OCR defaults:** English is the core default; IAClé ships French as a selectable language pack.
- **Release notes and GitHub:** English only.
- **Client-facing IAClé material:** French.

## Consequences

- The app needs real i18n plumbing — external locale files, not hardcoded strings.
- French OCR is a required language pack, not a core default.
- IAClé branding must not be merged into the core product; the brand is downstream only.
