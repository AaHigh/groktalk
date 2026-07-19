# groktalk/etc — Canonical Synced Configuration

This directory is **the one** hard-coded, always-in-sync copy of Aaron’s personal `etc` configuration.

## Purpose

This is the single source of truth for Aaron’s personal shell environment, aliases, and related configuration that Grok is expected to know and respect at all times.

It exists because:

- Friction reduction only works if Grok has reliable, up-to-date knowledge of Aaron’s actual command-line “instruction set.”
- Aaron’s real `/etc`-style configuration (especially `_alias`) lives on his machines. Manually keeping a live copy here is painful, but it is the agreed contract.
- Having one canonical location removes ambiguity. When Aaron updates his real configuration, he will sync it into this directory (even if the process is tedious). Grok must then treat the contents of this directory as current and authoritative.

## Contract

- **Grok’s responsibility**: Treat everything in this directory as the live, current state of Aaron’s personal configuration. Use it when making suggestions, especially around shell commands, aliases, and low-friction workflows.
- **Aaron’s responsibility**: When he modifies his real personal `etc` (or `_alias` file), he will copy the relevant changes into this directory so the shared corpus stays in sync.
- This is the **only** directory that carries this “always sync’d” guarantee. Other parts of `groktalk` may evolve more loosely.

## Contents (Current)

- `README.md` — This file (the spec and contract)
- `_alias` — Aaron’s personal short-command / alias definitions (to be synced when updated)
- (Future) Other personal shell config files as needed

## Analogy

This directory is to our human–AI collaboration what `/etc` is to a Unix system: the central, authoritative place where configuration lives. Everything else can be derived or regenerated, but this is the reference.

## Notes

- Do not treat this as a general “dotfiles” dump. Keep it focused on what Grok needs to reduce friction in real time.
- When Aaron adds or changes aliases, the expectation is that Grok will notice patterns and proactively suggest improvements or new short commands that fit his existing style.
- This directory is part of the permanent spec of the `groktalk` repository. It is not optional and should not be allowed to go stale.

Last updated: 2026-07-19 (initial creation)