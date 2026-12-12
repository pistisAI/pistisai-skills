# Automating a journey's acceptance test

A journey issue closes on "witnessed evidence", which is really two things: a mechanical assertion that the behaviour happened, and an artifact a person can look at. Both can be produced by CI. Automate them until the human step is *judgement on a green bundle*, not a rehearsal of the journey.

## Two layers, and why both

| Layer | Where | Runs | Answers |
|---|---|---|---|
| Headless | `test/acceptance/jN_<topic>_test.dart` | every PR, seconds | did the logic do the thing |
| Device | `integration_test/acceptance/jN_*.dart` | the acceptance job, minutes | does the real app, real runtime, real window do it |

The headless layer is where most journeys belong: ingestion, retrieval, tax math, backup/restore, CSV shape. It is fast, deterministic and has no display. The device layer is for what only the assembled app can prove — onboarding, chat through the runtime, window chrome, an approval gate.

## The runner constraint that shapes every PR

The Linux CI runner does not start the app twice in one job ("Unable to start the app on the device"). `integration_test/acceptance/all_test.dart` is therefore the single entry point, and a new journey file is added **to it**, not launched as its own job. Read that file for what runs today instead of keeping a list anywhere else.

## Recipe for one journey

1. Read the issue and its acceptance wording. The wording is the specification: if it says "cited to file and page", a character range does not satisfy it.
2. Find the real code path with grep before designing anything. State in the PR body what is real (the service, the exporter, the retrieval) and what is a stand-in (a deterministic reply string). Never invent model output and call it a test.
3. Assert the invariant that would break in production, plus its negative cases: a citation to a file that was never retrieved, a location past EOF, a receipt with no tax number, a restore with one row dropped. The negative case is what proves the assertion is load-bearing.
4. Wire a required CI job in the same PR, following the existing acceptance workflow's conventions (pinned action SHAs, ubuntu-24.04, a short timeout, a job name that reads as the journey).
5. Prove it can fail: break the behaviour deliberately, paste the red output, revert. The parent re-proves it independently.

## Fixtures: prefer a fake you control over a credential

- A loopback IMAP server (GreenMail) proves "two mailboxes, triage, drafts, and nothing sent" with no account and no secret. The decisive assertion there is transport-level — the server's state is identical before and after — not a grep for the word "send".
- A deterministic model-reply stand-in is legitimate when the journey is about what the app does with a reply (citation resolution, rendering), not about what a model writes.
- When a journey genuinely needs a real runtime, model or device, say which leg stays human and why. That sentence is what keeps the issue honest.

## Honesty gate

If the product cannot do what the journey's title claims, file the product gap and say the test pins the implemented seam. Do not rename the journey to match the code — a journey quietly redefined to something already true is the same failure as a test that cannot fail. Example: a journey about citing "file and page" when PDF extraction flattens pages is not satisfied by citing a character range; the missing page bookkeeping is its own issue, and the acceptance test says so.

## What still needs a person

Judgement on a diff, an approval decision, and hardware legs on platforms CI does not run (Windows, macOS, a real phone). Everything else — the run, the assertion, the screenshot, the artifact — is CI's job.
