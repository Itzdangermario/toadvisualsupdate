# CLAUDE.md – Toad's Visuals

Guide for Claude Code (and every other contributor) working on **Toad's Visuals**. Read it completely before
changing anything. The next version is **3.5.0** – see [docs/ROADMAP-3.5.md](docs/ROADMAP-3.5.md) and
[CHANGELOG.md](CHANGELOG.md).

---

## 1. What Toad's Visuals is

Toad's Visuals (formerly *TextureForge*) is a **client-side Minecraft Fabric mod** for visuals and quality of life:
its own cinematic main menu, a texture manager that mixes textures from resource packs with live 3D previews,
HUD and crosshair editors, PvP visuals (attack indicator, hit/kill/totem effects, fog and hitbox settings), cosmetics
that only the player sees, creator tools, an auction board for chat auctions and casino mini-games with **virtual
points only**. Press **Right Shift** in game to open it.

- Mod id `toadsvisuals`, Java package `dev.textureforge`, entrypoint `dev.textureforge.TextureForgeClient`.
- `"environment": "client"` – it never runs on a server and never needs a server mod.
- **No cheats.** Everything is visual or a convenience; servers can switch off info features with the opt-out bits.
- License: **All rights reserved** (see `LICENSE` in the source project). Do not change it.

## 2. Where things live

| Place | What it is |
|---|---|
| **This repository** (`Itzdangermario/toadvisualsupdate`, public) | The **release channel**: GitHub Releases with one JAR per Minecraft version, read by the mod's *Update Center*; workflows that create release drafts and check published releases; docs, roadmap, changelog and issues. **No mod source code is stored here.** |
| **Source project** (private, not on GitHub) | The Gradle project with the Java sources, resources, build scripts, translations and the Discord bot. Claude Code works there for the actual V3.5 implementation. This file is also kept in its root. |

If you only have this repository, you can work on documentation, issues, the workflows and `scripts/` – not on the
mod itself. Ask for the source project before touching mod code.

### This repository

```
.github/workflows/release-vorbereiten.yml   manual: creates a release DRAFT (never publishes)
.github/workflows/release-pruefen.yml       on "Publish release": checks the release, turns it back into a draft if wrong
.github/workflows/repo-pruefen.yml          on pushes / pull requests: syntax of scripts, workflows and issue forms
.github/workflows/labels-einrichten.yml     manual: creates the issue labels and the "V3.5" milestone (adds only)
.github/ISSUE_TEMPLATE/                     bug report, feature request, improvement
.github/labels.json                         the label set used by the issue forms
.github/pull_request_template.md            checklist for every pull request
.github/dependabot.yml                      monthly update PRs for the GitHub Actions versions
scripts/pruefe-release.mjs                  the release checks (Node 22, no dependencies)
VORLAGE-RELEASE-NOTIZEN.md                  template for release notes
docs/ROADMAP-3.5.md                         plan for 3.5.0
CHANGELOG.md                                all versions, newest first
```

### Source project (layout)

```
src/main/java/dev/textureforge/
  TextureForgeClient.java      client entrypoint (key binds, events, start-up)
  core/                        no Minecraft rendering: config (TFConfig), packs, archive, importer, index,
                               build (pack builder), preset, sky, select, category, creator, util
  client/                      everything that touches Minecraft
    ui/                        the Toad's Visuals screen: Ui (immediate-mode widgets), Gfx (drawing helpers),
                               TextureForgeScreen, Preview3D, pages/ (one class per settings page), FeatureIntro, Tour
    menu/                      main menus: CinematicMenuScreen + CinematicScene (3D night valley), ToadMenuScreen (classic)
    extras/                    the EXTRAS modules (HUD modules, effects, Disconnect Warning, Bid Board …)
    visual/ render/ anim/      PvP visuals, rendering helpers, animations
    cosmetics/                 capes, hats, wings, boats – only drawn on the own screen
    packs/ creator/ casino/    community packs, creator tools, casino games (virtual points)
    discord/ voice/ update/    Discord IPC + link, Simple Voice Chat HUD, Update Center
  mixin/                       Mixins (registered in toadsvisuals.mixins.json)
  updater/                     applies a downloaded update when Minecraft closes
src/main/resources/
  fabric.mod.json, toadsvisuals.mixins.json
  assets/toadsvisuals/         textures, shaders, post_effect, animations, font, i18n/ (UI translations),
                               lang/ (Minecraft keys), changelog.json (in-game "What's new"), community-packs.json, licenses/
src/coreTest/java/             small tests without Minecraft (gradlew coreTest)
versions/                      multi-version build: <mc>.properties, Preprocess.java, swaps.txt, gradle-26.x/ projects
tools/translate/               machine translation of the UI texts + hand overrides
bundled-packs/                 packs that are built into the normal (non-Modrinth) JAR
discord-bot/                   the community Discord bot (Node.js) – separate from the mod
SECURITY.md, MODRINTH-AUDIT.md every network address/file the mod uses; Modrinth review notes
```

## 3. Compatibility (do not change without the owner's permission)

| Minecraft | Java | Fabric Loader | Built by |
|---|---|---|---|
| 1.21.8, 1.21.9, 1.21.10, 1.21.11 | 21 | ≥ 0.17.3 | root Gradle project (Loom 1.13) with `-Pmc=<version>` |
| 26.1, 26.1.1, 26.1.2, 26.2, 26.3 | 25 | ≥ 0.19.3 | `versions/gradle-26.x/` (Loom 1.19, Gradle 9.8) from the same sources |

- Fabric API and Mod Menu versions are pinned per Minecraft version in `versions/<mc>.properties`. **Do not bump
  Minecraft, Loader, Loom, Fabric API or any other dependency** unless the owner asks for it.
- Optional integrations: Mod Menu, Simple Voice Chat, Skyboxify (`suggests` in `fabric.mod.json`).
- Version numbers (`mod_version` in `gradle.properties`) are **only changed when the owner asks**.

## 4. Building

```bash
# 1.21.x (root project; sources are written for 1.21.11)
./gradlew build                      # 1.21.11
./gradlew build -Pmc=1.21.8          # any other 1.21.x
# 26.x (own Gradle project per version, same sources)
cd versions/gradle-26.3 && ./gradlew build
# Modrinth build: no preinstalled third-party packs, Update Center only links to Modrinth
./gradlew build -Pmodrinth=true
# tests without Minecraft
./gradlew coreTest
```

- Output: `build/libs/toads-visuals-<version>+<mc>.jar`; release JARs are renamed `ToadsVisuals-<version>+<mc>.jar`.
- On Windows the owner uses the `MOD-BAUEN-*.bat` scripts (all versions, with/without packs).
- A normal JAR must stay **under 100 MB** (the build fails above that); the Modrinth JAR is about 5 MB.
- Clean `build/mc-1.21.8|9|10/classes` before building several 1.21.x versions in a row.

### Version-specific code

The sources target Minecraft 1.21.11 with Mojang's official names. `versions/Preprocess.java` rewrites them per version:

```java
//#if MC >= 26.1
//$$ code for 26.1 and newer (inactive lines start with //$$)
//#else
code for older versions
//#endif
```

There is **no `#elseif`** – nest blocks instead. `versions/swaps.txt` lists classes Mojang only renamed
(e.g. `Identifier` ↔ `ResourceLocation` before 1.21.11, `AvatarRenderState` ↔ `PlayerRenderState` before 1.21.9).
Every change must compile for **all nine** versions.

## 5. Coding conventions

- Java 21 language level for shared code (26.x builds run on Java 25 but the sources must stay valid for 21).
- Tabs for indentation, braces on the same line, short methods; follow the style of the surrounding file.
- Comments and user-facing texts in **simple English** (B1 level). UI texts go through `I18n.tr("…")`;
  new texts need German by hand in `assets/toadsvisuals/i18n/de_de.json`, the other languages via `tools/translate`.
- Settings live in `TFConfig` (with sane defaults and clamping); a new feature gets a switch and starts **off**
  unless the owner says otherwise.
- UI pages are immediate-mode (`Ui`), drawn with `Gfx`; keep the existing look (dark theme, rounded panels,
  `Theme` colours). Every button must do something – no placeholders.
- Items in UI previews: create stacks only through `Gfx.stack(item)` – on 26.x `new ItemStack(...)` crashes on the
  title screen ("Components not bound yet") because items get their components only when a world loads.
- Never log or send tokens, passwords or personal data. Never read browser cookies or launcher credentials.
  The Minecraft access token never goes to the project's servers.
- Gambling-style games use **virtual points only** – nothing can be bought, sent or paid out.
- Online features only after the player accepted the terms; in limited mode the mod makes **no** network requests.
  HTTPS only. Telemetry stays opt-in.

## 6. Performance requirements

Toad's Visuals must stay light enough for **low-end PCs**:

- A feature that is switched off costs nothing: no tick handlers, no render hooks doing work, no threads.
- No background loops or timers that run without a visible reason; network calls only on user action or at start
  after the terms were accepted.
- Render work happens once per frame at most; per-tick logic stays per tick. Cache geometry that does not change
  (e.g. the main-menu landscape is projected once per window size, with occlusion culling).
- No new allocations in hot render paths; reuse buffers. Avoid reflection in render code.
- No new heavy dependencies; prefer Minecraft's and Fabric's own APIs.
- Measure big changes (the 3.0.0 code was about 0.6 % of CPU samples on 1.21.11) and mention the result.

## 7. Modrinth requirements

- Build with `-Pmodrinth=true`: no bundled third-party packs, no self-download/installing updates (links only).
- Every file, address and network request is listed in `SECURITY.md` / `MODRINTH-AUDIT.md` – update them when
  this changes.
- No obfuscation, no remote code, no hidden network traffic, no cheats, client-side environment declared.
- Third-party assets only with a compatible licence, listed in `assets/toadsvisuals/licenses/`.
- Do not bypass, disable or manipulate malware scanners; never claim the mod is "scanner-approved".

## 8. Testing changes

1. `./gradlew coreTest` for the core.
2. Build **every** affected Minecraft version (all nine when shared code changes).
3. Start the game (Fabric dev run `./gradlew runClient`, or the built JAR in a test profile) for at least the oldest
   and newest version of each line (1.21.8, 1.21.11, 26.1, 26.3) and open the changed screens.
4. For menus and previews: also test on the title screen **before** joining a world (26.x item components!).
5. Report honestly: separate "tested in game", "only started" and "only compiled". Never claim untested results.

## 9. Read these before editing

- `gradle.properties`, `build.gradle`, `versions/README.txt`, `versions/swaps.txt` – build and version handling
- `src/main/resources/fabric.mod.json`, `toadsvisuals.mixins.json`
- `core/config/TFConfig.java` – every setting
- `client/ui/Ui.java`, `client/ui/Gfx.java`, `client/ui/TextureForgeScreen.java` – the UI system
- the page class of the feature you change (`client/ui/pages/…`) and its module in `client/extras/…`
- `SECURITY.md`, `MODRINTH-AUDIT.md`, `assets/toadsvisuals/changelog.json`
- here: `README.md` (release process), `scripts/pruefe-release.mjs`, `docs/ROADMAP-3.5.md`

## 10. Rules: avoid unnecessary changes

- Change only what the task needs. No drive-by refactors, renames, reformatting or moved files.
- Do not remove features, settings or source files without the owner's explicit OK.
- Do not change versions, dependencies, supported Minecraft versions, branding, the license or the mod id.
- Ask before adding a new feature that was not requested (especially ideas copied from other mods).
- Never commit secrets, `.env` files, `*.properties` with keys, JARs or build output.
- In this repository: never publish a release, never upload or replace JARs, never edit or delete existing releases;
  the workflows only create drafts – publishing is the owner's click.
- Keep commits small and explain *why*. Update `CHANGELOG.md` (section *Unreleased*) with every user-visible change.
