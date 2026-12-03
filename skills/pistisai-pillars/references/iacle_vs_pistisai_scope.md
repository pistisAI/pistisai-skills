# IAClé vs PistisAI Scope Boundary

PistisAI is the international platform focused on personal use and a general business side. IAClé is a separate Québec-specific entity built on this platform, with its own distinct roadmap driven by local requirements (e.g., Law 25 compliance, specific hardware/pricing for Quebec).

**Rule:** When scoping features or making architectural decisions, always determine if the requirement belongs to the generic PistisAI core (international scope) or the IAClé fork (Québec-specific scope). Do not merge IAClé's unique requirements into the main platform unless explicitly required by a global feature.