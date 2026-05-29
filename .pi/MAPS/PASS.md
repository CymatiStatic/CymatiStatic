# 🏛️ PASS — CymatiStatic

> **Project's Architectural System Significance — Internal perspective.**
>
> This file describes what matters *inside* `CymatiStatic` regardless
> of whether anyone else cares. Hot paths, fragile glue, critical configs,
> the things you'd lose sleep over if they broke.
>
> Compare to [`ASS_SLAVE.md`](./ASS_SLAVE.md), which only covers things
> that affect the global system. The two often overlap but not always —
> the intersection is where the most attention should go.

**Last synced:** `2026-05-29`

---

## Internal architecture summary

**Single-file repo:** `README.md` + git metadata. Nothing to architect.

The README is a static markdown landing page. No build step, no runtime, no state.

## Hot paths (most-traveled code paths)

None — this repo has no code paths. It is a static file.

## Fragile glue (things that break when poked sideways)

**Markdown rendering on GitHub.** If the README contains invalid markdown, GitHub's renderer may misbehave. Minor issue — not worth worrying about.

## Critical configs

| Config | Purpose | Failure mode if wrong |
|--------|---------|----------------------|
| `README.md` syntax | GitHub profile page render | Markdown renders incorrectly; broken links; profile page looks bad |

## Internal contracts (within this project)

**None.** This is a static file with no internal structure.

## Overlap with `ASS_SLAVE.md`

The following things are BOTH project-internal AND globally significant:

**Nothing.** This repo is completely isolated.

## Things that matter to this project but NOT globally

- **README formatting** — aesthetics only
- **Markdown validity** — GitHub's renderer tolerates most mistakes
- **Link accuracy** — broken links only affect visitors to the profile; no system impact

## Notes for future-Ben

**Maintenance:** Update `README.md` whenever:
1. A new npm package is published (`pam-maps`, `pi-skill-deck`, `pi-pager`, etc.)
2. A new project is added to the "Building" section (`AdHush`, `Spec-tator`, etc.)
3. Ben's focus areas or interests change

**Frequency:** Infrequent — probably quarterly or when a major project milestone hits.

**This repo should be archived if:** GitHub ever changes how org profile pages work (unlikely). Until then, it is a permanent, minimal-maintenance piece.
