# French-first vs English-first

**Rule:** PistisAI core is English-first; IAClé downstream is French-first.

## When it matters

- **Interface strings and labels:** English source, translated for IAClé.
- **Documentation:** English for PistisAI; French for IAClé.
- **OCR defaults:** English is the core default; IAClé ships French as a selectable language pack.
- **Release notes and GitHub:** English only.
- **Client-facing IAClé material:** French.

## Consequences

- The app needs real i18n plumbing — external locale files, not hardcoded strings.
- French OCR is a required language pack, not a core default.
- IAClé branding must not be merged into the core product; the brand is downstream only.
