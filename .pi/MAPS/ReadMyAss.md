# 📖 ReadMyAss — CymatiStatic

> Human-readable explanation of `CymatiStatic` and its place in CymaticAPPS.
> For the visual map see [`PAM_Slave.md`](./PAM_Slave.md).
> For global significance see [`ASS_SLAVE.md`](./ASS_SLAVE.md).
> For project-internal significance see [`PASS.md`](./PASS.md).

**Last synced:** `2026-05-29`

## *You Are Here*

```
🗺️  CymaticAPPS  ─── (Master Map: ../../../.pi/MAPS/ReadMyAss.md)
    ├── ⚙️ Meta / Scaffolding
    │   ├── CymatiStatic         ◀── *YOU ARE HERE*
    │   └── ...
    └── ...
```

## What is CymatiStatic?

The **GitHub profile README repo** for the `CymatiStatic` organization account.

This is a special repo with a magic name: `CymatiStatic/CymatiStatic`. GitHub renders its `README.md` on the organization profile page (`github.com/CymatiStatic`). It is not a runnable project — just a landing page.

The README lists:
- Published npm packages (`pam-maps`, `pi-skill-deck`, `pi-pager`)
- Projects in development (`AdHush`, `Spec-tator`)
- Ben's areas of focus (agentic AI, developer tooling, etc.)

## How CymatiStatic relates to the rest of CymaticAPPS

```mermaid
graph LR
    GH["GitHub<br/>(external)"]
    Org["CymatiStatic org<br/>(GitHub profile)"]
    This["CymatiStatic/CymatiStatic<br/>(this repo)"]
    Packages["Published packages<br/>(pam-maps, pi-skill-deck, etc.)"]
    
    GH -->|renders| Org
    Org -->|reads from| This
    This -->|links to| Packages
```

### In plain English

- **CymatiStatic is purely external-facing** — it has zero architectural significance inside the CymaticAPPS monorepo
- **It is metadata about published work** — links to npm packages and projects in development
- **It is read-only** — no code imports from it; no other systems depend on it
- **Changes to it do not affect anything in CymaticAPPS** — it is completely isolated

## How to run / use

Not applicable — this repo has no runtime, no scripts, no commands. It is a static markdown file published on GitHub.

To edit the profile page: edit `README.md` and push to `main` branch. GitHub renders it automatically on the org profile.

## Where to go next

| If you want to... | Read this |
|-------------------|-----------|
| See what affects the global system | [`ASS_SLAVE.md`](./ASS_SLAVE.md) |
| See what's internally important | [`PASS.md`](./PASS.md) |
| See the visual file map | [`PAM_Slave.md`](./PAM_Slave.md) |
| Go back to the monorepo overview | `../../../.pi/MAPS/ReadMyAss.md` |
| View the GitHub profile | `https://github.com/CymatiStatic` |
