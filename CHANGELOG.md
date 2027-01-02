# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added

- Minecraft 26.4 and 26.4.1 support (Fabric + NeoForge)

### Fixed

- Dedicated servers crashing at startup on Minecraft 1.20.1 through 26.3 (Fabric, NeoForge and Forge).
  The crash was introduced in 0.5.0 together with the in-game config screen.

## [0.5.0]

### Added

- Minecraft 26.3 support (Fabric + NeoForge)
- In-game config screen built with vanilla widgets (no extra dependencies)
  - Opens from the mod list: Config button on NeoForge/Forge, ModMenu entry on Fabric (when ModMenu is installed)
  - Key binding "Open Config Screen" (unbound by default, category "Miner's Market")
  - Edits all `minersmarket.toml` settings with validation, tooltips, and Reset to Defaults
  - Saves to the local config file preserving comments and applies immediately (same semantics as `/minersmarket config reload`)
  - Shows a notice that the settings are local, with a warning when connected to a world hosted by another player
- Time-limit game mode: the player with the highest sales when the timer expires wins
  (`game.mode = "time_limit"`, `game.time_limit_seconds`).
- Score display settings for time-limit mode (`score_display.always_show`,
  `score_display.hide_remaining_seconds`): show the full ranking during the game, and
  optionally hide it once the remaining time drops below a threshold.
- Game mode, time limit and score display rows on the in-game config screen.

### Changed

- Config schema version is now `2`. Existing `minersmarket.toml` files load unchanged and
  keep the previous target-amount behaviour.

## [0.4.0]

### Added

- Minecraft 26.2 support (Fabric + NeoForge)
- Minecraft 26.1.2 support (Fabric + NeoForge)
- Minecraft 26.1.1 support (Fabric + NeoForge)
- Minecraft 26.1 support (NeoForge)
- Server-side configuration via `config/minersmarket.toml` with `/minersmarket config reload`
- Configurable automatic market generation on world load
- `/minersmarket market generate` command to manually generate the market
- Configurable game target sales and start countdown
- Configurable price event interval, duration, and change magnitude
- Configurable starter items (toggle, player count, bread count, pickaxe Fortune level)

## [0.3.0]

### Added

- Minecraft 1.21.11 support (Fabric + NeoForge)
- Minecraft 1.21.10 support (Fabric + NeoForge)
- Anvil sound effect and styled title on game start
- CurseForge release automation scripts
- Modrinth release automation scripts

### Changed

- Removed Architectury API runtime dependency (native platform registration)

## [0.2.0]

### Added

- Price event mechanics with dynamic ore pricing
- Minecraft 1.21.9 support (Fabric + NeoForge)
- Minecraft 1.21.8 support (Fabric + NeoForge)
- Minecraft 1.21.7 support (Fabric + NeoForge)
- Minecraft 1.21.6 support (Fabric + NeoForge)
- Minecraft 1.21.5 support (Fabric + NeoForge)
- Minecraft 1.21.4 support (Fabric + NeoForge)
- Minecraft 1.21.3 support (Fabric + NeoForge)
- Minecraft 1.20.1 support (Fabric + Forge)

### Fixed

- Swapped prices for gold ingot and gold ore on market signs
- Client state and HUD not resetting when leaving world

## [0.1.0]

### Added

- Core game loop: mine ores, sell to merchant, earn 10,000 gold to win
- Miner's Pickaxe special item
- Game Start and Reset blocks
- Merchant NPC entity with selling system
- HUD overlay for sales and play time display
- Game flow with countdown, win titles, and reset broadcast
- Programmatic market structure generation at spawn
- Equipment and night vision granted on spawn/respawn
- Minecraft 1.21.1 support (Fabric + NeoForge)
