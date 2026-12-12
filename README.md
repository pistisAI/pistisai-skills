# pistisai-skills

The index of Pistisai agent skills. Every skill lives in its own repository; this one exists to point at them, so there is a single place to see what exists, what it does, and where to get it.

All skills are MIT licensed.

## Skill repositories

| Repository | Skill | What it does | Skill path in the repo |
|---|---|---|---|
| [pistisAI/pistisai-pillars](https://github.com/pistisAI/pistisai-pillars) | `pistisai-pillars` | The pillar pack, bundled in one skill: Aiman (face), Aigent (engine), Aidration (flow), Aimotions (heart), with what the agent is for and the rules about the rules. | `skills/pistisai-pillars/SKILL.md` |
| [pistisAI/pistisai-mindmap](https://github.com/pistisAI/pistisai-mindmap) | `pistisai-mindmap` | The view layer: a live graph of what the agent knows about a person or a business, with every claim traceable to its source. | `skill/pistisai-mindmap/SKILL.md` |
| [pistisAI/ca-law](https://github.com/pistisAI/ca-law) | `ca-law` | Canadian federal and Québec statute lookup — verbatim parsers for the Criminal Code, the Civil Code of Québec, and eleven provincial and territorial adapters. | `SKILL.md` |

## Installing a skill

Each repository says where its skill sits. Copy that directory into the skills folder of your agent runtime:

```bash
git clone https://github.com/pistisAI/pistisai-pillars.git
cp -r pistisai-pillars/skills/* ~/.hermes/skills/
```

A skill that should be present in every session, without being asked for, is added to the runtime's auto-load setting — `skills.auto_load` in Hermes. The pillar pack is designed for that: doctrine is worth nothing if the agent only reads it when it thinks to.

## Adding a skill here

- **One skill or one coherent pack per repository.** A pack is several skills that only make sense together; anything else gets its own repo.
- **The repository states its skill path** in its README, in the table above, and in this list.
- **MIT, and no private data.** These repos are public: no personal information, no credentials, no single deployment's wiring (environment names, repositories, boards, channel identifiers, ports). A skill says what to do, not how one particular installation is set up.
- **Version it.** A skill carries `version:` in its frontmatter; a change in behaviour is a change in version.

## History

The pillar skills lived in this repository until 2026-12-12. They moved to [pistisAI/pistisai-pillars](https://github.com/pistisAI/pistisai-pillars) — v2.0.0 as five separate skills, v3.0.0 bundled into one — so that each skill is its own repository and this one is only the index. Git history for those files remains here.

## License

MIT. See [LICENSE](LICENSE).
