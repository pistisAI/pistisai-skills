---
name: pistisai-sealed-inference
description: "Sealed profile inference host hardware and cloud rules."
version: 1.0.0
author: the agent Maltek
license: MIT
metadata:
  pistisai:
    pillar: aigent
    titan: Koios
    direction: North
---

# Sealed Inference Host Workflow

Use when determining if a machine can run a local model under a sealed profile, or when deciding whether cloud inference is acceptable for a sealed user.

## Sealed is not offline (owner, 1 Dec 2026)

Sealing governs **egress of the user's data**, not connectivity:

- **Inbound product traffic is allowed** — installer, model files, signed updates, package fetches.
- **Outbound user data is forbidden** — documents, mail, conversations, embeddings, telemetry, crash dumps.
- **The user's own third-party files stay reachable** (their Drive, their mail server): that is existing access, not an export.

So the real proof is a **network egress audit** (network up, every connection captured, no user content leaves) **plus** the disconnected run. Updates must be signature-verified.

## Sealed rule

A sealed profile **blocks** when local inference is not possible. It does not warn-and-proceed, and it never silently falls back to cloud. If a machine cannot load a decent local model, the honest answer is "this machine cannot run the model you need."

## Sealed defaults to local; escalation is narrow (owner, 1 Dec 2026)

Sealed mode runs a decent local model on the machine. For **larger intelligence** it may reach **industry-approved, DPA-backed providers only**, through the existing Cloud services consent switch — never an open internet model, never a silent fallback when the local model is weak, never a per-provider consent flow.

Personal setups may use cloud inference with consent.

## When a customer exception may be considered

Cloud inference is legal in a sealed profile ONLY when ALL FOUR hold:

1. **Customer explicit approval** — recorded, attributable, and revocable, not a checkbox buried in a wizard.
2. **Field legality** — the customer's professional rules allow it (notary, lawyer, etc. secrecy rules are theirs to determine, not ours to assume).
3. **Provider documented** — location of processing, retention policy, and a signed data-processing agreement.
4. **Scope defined** — the approval names *what* may leave (task, document class, or question), not "the agent may use the internet."

## Reference hardware (owner, 1 Dec 2026)

- **Mac Studio M5/M6 with 96 GB+ unified memory** — the owner's preferred complete sealed infrastructure.
- **NVIDIA DGX Spark (128 GB)** — the standing reference for local AI; every local-performance claim is measured against it, whether or not a customer buys one. Canadian price has risen ~75–100% since launch (reported C$5,617 at launch; CA$11,150–11,999 in Dec 2026), so never quote a hardware price as stable.
- **Beelink GTi15** — cheap entry point, expensive once configured up; treat as the floor, not the recommendation.
- **AMD Strix Halo boxes (e.g. GMKtec EVO-X2 128 GB, CA$5,299)** — the non-Apple 128 GB option.

## Hardware floor for sealed inference

The hardware must be able to load a decent local model:

- **70B at 4-bit** (Q4_K_M) needs ~42.8 GB of weights alone.
- Realistic sealed floors:
  - Mac Studio with 96 GB unified memory (M5 Ultra)
  - Apple Silicon with 128+ GB unified memory
  - AMD Ryzen AI Max+ 395 with 128 GB LPDDR5X
  - NVIDIA RTX 5090 with 32 GB VRAM (GIGABYTE WINDFORCE OC CAD$9,999)

## Spill-only local is acceptable

Spilling from VRAM into system RAM keeps inference **on the machine**. It is slower, not exposed, and acceptable for a sealed profile.

## Cloud-hosted local LLM

**Cloud local LLM** (model hosted on a private server and reached by API) counts as cloud for a sealed profile: the data path leaves the machine. It is not an escape hatch.

## Hardware research workflow

When asked for hardware options that meet sealed inference requirements:

1. **Tier by capacity** — list options grouped by memory and compute tier.
2. **Prices with sources** — cite Apple CA newsroom, retailer sites, Amazon.ca, Canada Computers.
3. **Apple vs Windows alternatives** — compare unified memory boxes vs discrete GPU mini-PCs.
4. **Do not invent numbers** — use actual published prices at the time of query.

## Pitfall

Never suggest a Mac mini for a sealed profile inference host — even the M6 starts at $1,249 CAD but has only 8–24 GB unified memory, which cannot load a 70B model in 4-bit. A sealed customer needs a machine that can actually load a decent local model.
