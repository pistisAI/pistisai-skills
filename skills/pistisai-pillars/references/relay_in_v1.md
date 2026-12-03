# Relay, Tailscale, and Device Sync in v1

## Rule

The relay/tunnel infrastructure is in v1 as **core infrastructure**, not as a client-facing feature. The relay is how devices connect to the desktop hub; the web and mobile clients are thin clients that route through it.

## Evidence

- `services/tailscale-relay` exists in the codebase (Dockerfile, `src/`, `test/`).
- Closed issues #1155, #1219, #493 show the relay verifies devices, routes traffic, and connects web/mobile/desktop.
- Testing the app requires the relay — without it there is no multi-device sync surface to test.

## What is in v1

- **Relay infrastructure** — the service that routes traffic through the primary desktop.
- **Desktop hub** — the main desktop app that hosts the relay and is the sync source of truth.
- **Client connections** — mobile and web clients that reach the desktop via the relay.

## What is out of v1

- **Mobile app UI** — the phone client can be built, but the user-facing phone experience is not part of v1.
- **Hosted web app** — the web is a sync surface, not a hosted product.

## Consequences

- **Q32** — the desktop is not "desktop only, no server"; the answer is **b) yes, sign-in and sync**.
- **A11 / Q29** — Tailscale relay is core infrastructure, not an enterprise add-on.
- **Q40** — hosting in Québec/Canada is live, because the relay carries customer traffic.
