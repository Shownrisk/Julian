# Changelog

All notable changes to PlutoBrain will be tracked here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) loosely, and this project uses semantic versioning where:

- **Major** — structural changes that require existing users to migrate
- **Minor** — new skills, new sections, or significant skill rewrites
- **Patch** — bug fixes, doc clean-ups, small skill edits

---

## [v2.0] — 2026-05-15

Skill system upgrade — turns the vault from a passive notes folder into a self-wiring brain. The source-of-truth (your markdown vault) is unchanged; everything added is additive.

### Added

- **Conventions folder** (`05 Skills/conventions/`) — 7 cross-cutting rule files (brain-first, quality, capture-routing, page-format, tiered-enrichment, model-routing, test-before-bulk) + README. Every skill references them; update once, apply everywhere.
- **`RESOLVER.md` skill dispatcher** — intent → skill routing table.
- **Entity templates** (`00 Notes/_templates/`) — 5 templates (person, company, place, concept, vehicle) + README, in the compiled-truth + timeline page format.
- **`typed-links`** — zero-LLM regex extractor that turns wikilinks into typed graph edges (`works_at`, `founded`, `attended`, `drives`, `lives_in`, …). Output: `typed-edges.jsonl` at vault root. Script: `05 Skills/scripts/typed-links-extract.py`.
- **`signal-detector`** — per-turn entity capture into `inbox/.signals/` for `/sync` to consume.
- **`dream-cycle`** — daily scheduled maintenance: typed-graph refresh + `/lint` + a prioritized morning digest.
- **`routing-eval`** — validates RESOLVER routing against JSONL fixtures (`05 Skills/eval/`) + a Python runner.
- **`skillify`** — 10-item durable-skill audit (triggers, fixtures, tests, resolver entry, MECE check) before any new skill ships.
- **Optional brain CLI runtime (not bundled)** — v2.0 is compatible with an optional hybrid-search + MCP layer, but it is not included in this template. The Python scripts in `05 Skills/scripts/` are the shipped implementation; all v2.0 features work without any CLI.
- **`RELEASE_NOTES.md`** — full v2.0 changelog + migration notes.

### Changed

- **`CLAUDE.md`** — required-reading order now includes `RESOLVER.md` (#6) and `05 Skills/conventions/` (#7); adds Conventions, Scheduled-tasks, and entity-page-format (compiled-truth + timeline) sections; skills list expanded with the 5 new skills.
- **`README.md`** — "New in v2.0" section, expanded skill inventory, and v2.0 folder-tree annotations.
- **`lint`** — now also flags missing TLDRs, missing Counter-Arguments sections, and contradictions between pages.

### Not changed

- Vault folder structure — same as v1.x.
- Existing skills — still work as-is; new conventions are additive.
- Source-of-truth — markdown vault remains canonical; `typed-edges.jsonl` is derived.

---

## [v1.3] — 2026-05-08

### Added

- **README demo GIF** — split-screen showing a real Obsidian graph view on the left and an animated terminal on the right where Claude reads the vault and lists its folders. Sells the concept in 7 seconds. Lives at `media/demo.gif`.

---

## [v1.2] — 2026-05-08

### Added

- **README badges** — License, Obsidian, Claude Code, Discord, YouTube walkthrough.
- **Watch the walkthrough** callout near the top of the README linking the YouTube video.
- **Community section** in the README — Discord, YouTube channel, Instagram.

### Changed

- **SETUP_GUIDE.md** Steps 7-13 renumbered to 7-12. The previous awkward "Step 7 (skipped)" placeholder is gone — Step 7 is now "Start your daily note habit" and the rest of the steps shift down by one.

---

## [v1.1] — 2026-05-08

### Changed

- **`brain-setup` skill rewritten as a 10-round deep interview.** Previously a 5-round profile-style fill of `CLAUDE.md`. Now produces THREE foundation files: `CLAUDE.md`, `GOALS.md`, `patterns.md`. New rounds cover:
  - Stress behavior and operating style
  - Failure modes captured as named patterns Claude can flag back at the user
  - Gating conditions (what has to be true before X)
  - Key relationships
  - Daily / weekly rhythm
  - Prime directive (the ONE sentence Claude grounds every response in)
- An "express" variant was added for users who want a 4-round version (~10-15 min) instead of the full 30-45 min.
- The skill now defines an explicit "what good looks like" bar so Claude knows when an interview was too shallow and proactively pushes for more depth.

### Added

- `.claude/commands/brain-setup.md` — slash-command shim (was missing from v1.0).
- `.claude/commands/divergence-check.md` — slash-command shim (was missing from v1.0).
- `IDEAS.md` — community feature requests can be triaged here.

### Changed

- `.claude/commands/import-videos.md` simplified into a generic template stub users can adapt to their own importer or delete.

---

## [v1.0] — 2026-05-07

### Added

- Initial public release.
- Full Obsidian + Claude Code knowledge OS scaffold.
- 14 skills: `brain-setup`, `deep-context-fill`, `new-project`, `weekly-update`, `pre-mortem`, `sync`, `save`, `ingest`, `query`, `autoresearch`, `canvas`, `lint`, `refine`, `divergence-check`.
- Layered improvements built on top of the base structure:
  - TLDR-first pages
  - Counter-Arguments & Data Gaps blocks (mandatory on concept and synthesis notes)
  - Token-budget tiers L0–L3 for progressive disclosure
  - Contradiction detection (via `/lint`)
  - `/divergence-check` skill for scheduled bias passes
- PARA folder structure (Projects / Areas / Resources / Archives via the `03` and `04` folders).
- 30-minute SETUP_GUIDE.md from zero (Obsidian → Node → Claude Code → first session).
- MIT license.
