# Changelog

All notable changes to **Toad's Visuals** are listed here, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/)
(`3.5.0`, test builds `3.5.0-test.1`). The full player-facing notes of every version are on the
[Releases](https://github.com/Itzdangermario/toadvisualsupdate/releases) page and in the mod under *What's new*.

Supported Minecraft versions (Fabric): **1.21.8, 1.21.9, 1.21.10, 1.21.11** (Java 21) and
**26.1, 26.1.1, 26.1.2, 26.2, 26.3** (Java 25).

## [Unreleased] – 3.5.0

Development of 3.5.0 has started. Planned work is tracked in [docs/ROADMAP-3.5.md](docs/ROADMAP-3.5.md) and in the
issues of the **V3.5** milestone. Add every user-visible change here while it is being built.

### Added
- *(nothing yet)*

### Changed
- *(nothing yet)*

### Fixed
- Minecraft 26.1–26.3: opening Toad's Visuals on the title screen before joining a world no longer crashes with
  "Components not bound yet" (the introduction, casino, mini games, cosmetics, hotbar, auction and HUD previews).
  Item previews that cannot be drawn are now left out instead of crashing the screen. *(fixed after the 3.0.0
  release; ships with the next published version)*

### Removed
- *(nothing yet)*

### Repository
- `CLAUDE.md`, this changelog, the 3.5 roadmap, issue forms (bug, feature, improvement), a pull request template,
  labels and a check workflow for the repository; the release workflows use the Node 24 versions of
  `actions/checkout` and `actions/setup-node`.

## [3.0.0] – 2026-11-27

Toad's Visuals V3.

### Added
- Cinematic main menu (new default): 10-second intro, 3D night valley with the block-built TOAD VISUALS logo, player
  on a platform, left navigation, menu sounds, quit question, Discord button. Classic and Minecraft menus stay available.
- Partners showcase, Discord Rich Presence (always on, privacy switches), Server+ (servers, manage, settings).
- Welcome introduction for new users; Disconnect Warning extra.
- Stream lobby for the casino games (viewers pay with the server's money; payouts are always clicked by hand),
  new games (Higher or Lower, Mines, Elytra Crash, Plinko, Slots), Blackjack splits/insurance; solo games use
  virtual points only.
- Bid Board price history; extras: Background FPS, effect timers, Auto-HUD, kill feed, inventory item pop,
  keybind search, voice chat HUD.
- Crosshair Studio V3 (hitmarker and target markers with their own settings, presets, share codes).
- Attack indicator styles, Remove Fog per fluid/dimension, jump rings, extra totem settings, custom hitboxes
  (servers can switch off Remove Fog and custom hitboxes).
- 13 custom boat models, nick styles, 11 generated skies, profile card on the home page.
- 22 community packs from Modrinth under their own open licences.

### Changed
- Translations for all new texts (German by hand; es, pl, fr, it, pt, nl, tr, ru machine-translated with corrections).
- Discord linking uses the player certificate, or Minecraft's own join check at Mojang; the login token never goes
  to the project's servers; HTTPS only.
- Performance: features cost nothing while off; several checks moved from per frame to per tick.

### Fixed
- Skins no longer stay Steve/Alex when Minecraft gets the profile late.

### Removed
- Stream Drops (Twitch giveaways and chat games); the mod no longer connects to Twitch.
- The "daquavious purple" pack; old Supabase and Appwrite settings.

## [2.5.0] – 2026-11-21

The big expansion: customization, creator tools, HUD, quality of life and trading – cursor trail, cape selector
(41 built-in capes), accessories, banners, low-poly cosmetics, streamer and auction tools (Bid Board), performance work.

## [2.2.0] – 2026-11-15

New logo, icons and first start; new menu layout; reworked crosshair; new extras (damage numbers, swing animations,
screen effects, weather & light, Optimise FPS Fully, 3D title screen, reach ring and more); particles and performance.

## [2.1.0] – 2026-11-13

Oldest release in this repository (the start of the Update Center channel).

[Unreleased]: https://github.com/Itzdangermario/toadvisualsupdate/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/Itzdangermario/toadvisualsupdate/releases/tag/v3.0.0
[2.5.0]: https://github.com/Itzdangermario/toadvisualsupdate/releases/tag/v2.5.0
[2.2.0]: https://github.com/Itzdangermario/toadvisualsupdate/releases/tag/v2.2.0
[2.1.0]: https://github.com/Itzdangermario/toadvisualsupdate/releases/tag/v2.1.0
