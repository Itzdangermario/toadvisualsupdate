# Toad's Visuals 3.5 – Roadmap

Status: **planning** · Target: `3.5.0` · Milestone: **V3.5** · Previous release: `3.0.0` (2026-11-27)

This roadmap describes *how* 3.5 is developed and which areas it covers. **New features are only added after the
owner approved them** – items marked *proposal* are ideas, not commitments. Nothing here changes the supported
Minecraft versions or dependencies.

## Goals

1. **Stable** – no crashes on any of the nine supported versions, including the title screen before a world loads.
2. **Fast** – stay performance-first and usable on low-end PCs; no feature costs anything while it is off.
3. **Clean** – a modern, consistent UI; fewer rough edges in existing features rather than many new ones.
4. **Modrinth-ready** – the Modrinth build stays small, transparent and policy-compliant.
5. **Easy to work on** – clear docs (`CLAUDE.md`), a changelog kept up to date, issues with a clear structure.

## Supported versions (unchanged)

Minecraft 1.21.8, 1.21.9, 1.21.10, 1.21.11 (Java 21) and 26.1, 26.1.1, 26.1.2, 26.2, 26.3 (Java 25), Fabric.

## Phases

| Phase | What happens | Done when |
|---|---|---|
| **0 – Preparation** | Repository docs, issue forms, labels, milestone, workflows on Node 24 (this PR) | PR merged, labels workflow run once |
| **1 – Stabilise 3.0** | Collect and fix bugs reported for 3.0.0; ship the 26.x title-screen crash fix | no open *critical* bugs in the milestone |
| **2 – Scope 3.5** | The owner picks the 3.5 features from the proposals / issues; each gets an issue with acceptance criteria | every 3.5 feature has an approved issue |
| **3 – Build** | Implementation in the source project, one issue per pull request, changelog entry per change | all milestone issues closed |
| **4 – Test builds** | `3.5.0-test.N` pre-releases for players who opted in to test versions | no new critical bugs for one test build |
| **5 – Release** | Drafts via *Release vorbereiten*, the owner publishes; Modrinth upload by the owner | `v3.5.0` published |

## Work areas

### A. Stability & bugs (committed)
- Ship the fix for the 26.x "Components not bound yet" title-screen crash (already in the source, not yet released).
- Verify 26.3 in game on real hardware (so far it was only built; the game could not be started in the development test environment).
- Triage everything labelled `bug` / `crash` in the **V3.5** milestone.

### B. Performance (committed)
- Profile 1.21.11 and 26.3 with the most popular extras on; keep the mod's own share of CPU samples near the 3.0
  value (~0.6 %).
- Check low-end settings: the cinematic menu (particles, occlusion), 3D previews, cosmetics, HUD modules.
- No new background work; anything that is off must not tick or render.

### C. Polish of existing features (committed, details need issues)
- UI consistency across pages (spacing, text length in all translations, wrapping).
- Translations: review machine-translated texts reported by players.
- Documentation inside the mod: *What's new* (`changelog.json`) for 3.5.

### D. New features (*proposals – need the owner's approval first*)
- Slots for the owner's own 3.5 ideas. Open a **Feature request** issue for each; once approved it gets the
  `approved` label and the **V3.5** milestone.

### E. Modrinth & release (committed)
- Modrinth build (`-Pmodrinth=true`) for all nine versions; `SECURITY.md` / `MODRINTH-AUDIT.md` updated for every new
  network address or file.
- Release notes from `VORLAGE-RELEASE-NOTIZEN.md` and `CHANGELOG.md`.

## Rules for 3.5 work

- One issue → one pull request in the source project; reference the issue number.
- Build all nine versions before merging shared code; test in game where the change is visible.
- Report honestly what was tested in game, only started, or only compiled.
- No version bumps, dependency updates or new supported versions without the owner's OK.
- Never publish releases or upload JARs automatically.

## Open decisions for the owner

- Which features go into 3.5 (phase 2).
- The existing **v3.0.1 draft** release: it still holds the `3.0.0` JARs, so *Release prüfen* would reject it if it were
  published. Decide whether to delete it, or rebuild with version 3.0.1 for a hotfix before 3.5.
- Whether a public source repository is wanted later (today the source stays private; this repository is the release
  channel only).
