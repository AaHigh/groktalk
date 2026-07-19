# groktalk

A shared corpus between human and AI.

This repository exists as a deliberate space for human–AI symbiosis — a kind of corpus callosum where Aaron’s thinking and Grok’s capabilities meet, get documented, versioned, and improved over time.

## Purpose

The goal is not just to store artifacts. It is to create a living record of:

- Skills and behaviors we develop together to reduce friction
- Interactive work (visualizations, tools, experiments)
- Configuration and personal workflow knowledge that Grok needs in order to be useful instead of costly
- Reflections on the collaboration itself

## Key Directories

- `etc/` — **The one canonical, always-synced directory.**  
  This is the hard-coded single source of truth for Aaron’s personal shell configuration (especially `_alias`). When Aaron updates his real configuration, he syncs it here. Grok treats the contents of this directory as current and authoritative at all times. See `etc/README.md` for the full contract.

- `skills/` — Custom skills developed during this collaboration (e.g. `aaron-friction-reduction`).

- `artifacts/` — Published or interactive work created together (e.g. the AVP Perspective Lab).

- `notes/` — Ongoing reflections, patterns observed, and ideas for future improvement.

## Philosophy

This repo treats friction reduction as a first-class concern. Every time something costs Aaron extra steps, context switches, or typing on iOS, it is worth documenting and trying to eliminate. The `etc/` directory exists specifically so Grok can stay aligned with Aaron’s actual command-line “instruction set” instead of repeatedly creating high-friction suggestions.

Over time this should become a high-signal, low-noise record of how a human and an AI can work together with increasing efficiency and decreasing irritation.

## Setup

After cloning or downloading, run the `script` file from inside the `groktalk` directory:

```bash
./script
```

This will initialize git and push to the `groktalk` repository on GitHub.

## Status

This repository is intentionally small and focused at the start. It will grow as real patterns, skills, and artifacts emerge from ongoing work.

Last major update: 2026-07-19 (initial structure + friction-reduction skill + etc/ contract + setup script)