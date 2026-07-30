# pm-os-archive

Consolidated archive of the PM OS work through July 2026. Four repos merged into
one, with full commit history preserved.

**Live sites**

- Landing page — https://vivekally.github.io/pm-os-landing/
- Investor deck — https://vivekally.github.io/pm-os-deck/
- Clickable prototype — https://vivekally.github.io/pm-os-prototype/
- Second Brain designs — https://vivekally.github.io/PM-OS-with-Second-Brain/

Those URLs are served by the four original repos, which are archived and
read-only. GitHub Pages publishes at `/<repo-name>/`, so those paths belong to
those repos permanently and cannot be reproduced from this one.

**Active work continues in [pm-os-drift](https://github.com/vivekally/pm-os-drift)**,
which re-sequenced the product around a different buyer and a different wedge.
This repo is the record of what came before it.

## Layout

```
second-brain/   PM OS with Second Brain — design doc, DESIGN.md, three HTML prototypes
landing/        marketing landing page — Vite + Tailwind + TypeScript
deck/           investor deck — web version plus PPTX, every market claim cited
prototype/      clickable prototype covering phases 1 through 3 — Vite + Tailwind
```

## History

Merged with `git subtree`, so every original commit is reachable here rather than
squashed. 22 commits came across:

| Directory | Source repo | Commits |
|---|---|---|
| `second-brain/` | vivekally/PM-OS-with-Second-Brain | 13 |
| `landing/` | vivekally/pm-os-landing | 4 |
| `prototype/` | vivekally/pm-os-prototype | 4 |
| `deck/` | vivekally/pm-os-deck | 1 |

Two side branches from `pm-os-landing` are preserved here as
`legacy/landing/backup-pre-rework-2026-07-09` and
`legacy/landing/rework-copy-and-conversion`. `PM-OS-with-Second-Brain`'s
`docs/pm-os-design` branch needed no separate preservation — `main` already
contains it through PR #4.

## Running the pieces

`deck/` and `second-brain/designs/` are self-contained HTML with no build step:

```bash
open deck/index.html
```

`landing/` and `prototype/` are Vite projects:

```bash
cd landing && npm install && npm run dev
```

Each retains its own `package.json`, so this is a folder of four independent
projects, not a workspace. There is no root-level build.

## What changed after this archive

The design in `second-brain/docs/` targets a PM individual contributor buying a
guided context builder at $29-39/mo. That was reversed on 2026-07-29: the buyer
became the Head of Product, the wedge became a weekly strategy drift report, and
pricing moved to a done-with-you install. The reasoning lives in `pm-os-drift`,
not here. Read this repo as history, not as current direction.
