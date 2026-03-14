# POEFixer Documentation

Welcome to the official POEFixer documentation hub. POEFixer is a comprehensive overlay and automation toolkit for Path of Exile 2 (and Path of Exile 1).

**[Discord](https://discord.gg/ysg64jfG62)** — Join our community for support, updates, and discussions.

---

## User Guides

| Language | Wiki | Plugin Development Guide |
|:---------|:-----|:-------------------------|
| **English** | [Wiki (EN)](wiki_en) | [Plugin Guide (EN)](Plugin-Development-Guide) |
| **Русский** | [Wiki (RU)](wiki_ru) | [Plugin Guide (RU)](Plugin-Development-Guide-RU) |
| **Deutsch** | [Wiki (DE)](wiki_de) | [Plugin Guide (DE)](Plugin-Development-Guide-DE) |
| **Francais** | [Wiki (FR)](wiki_fr) | [Plugin Guide (FR)](Plugin-Development-Guide-FR) |
| **Espanol** | [Wiki (ES)](wiki_es) | [Plugin Guide (ES)](Plugin-Development-Guide-ES) |
| **Portugues (BR)** | [Wiki (PT)](wiki_pt) | [Plugin Guide (PT)](Plugin-Development-Guide-PT) |
| **Thai** | [Wiki (TH)](wiki_th) | [Plugin Guide (TH)](Plugin-Development-Guide-TH) |
| **Ukrainian** | [Wiki (UA)](wiki_ua) | [Plugin Guide (UA)](Plugin-Development-Guide-UA) |
| **Japanese** | [Wiki (JA)](wiki_ja) | [Plugin Guide (JA)](Plugin-Development-Guide-JA) |
| **Korean** | [Wiki (KO)](wiki_ko) | [Plugin Guide (KO)](Plugin-Development-Guide-KO) |
| **Chinese** | [Wiki (ZH)](wiki_zh) | [Plugin Guide (ZH)](Plugin-Development-Guide-ZH) |

---

## Quick Navigation (EN)

| # | Tab | Description |
|:--|:----|:------------|
| 1 | [Login (Trade Browser)](wiki_en#1-login-trade-browser) | Built-in browser for trade URL management |
| 2 | [Trade](wiki_en#2-trade) | Real-time WebSocket trade monitoring and auto-stash |
| 3 | [Settings](wiki_en#3-settings) | Game mode, scanner type, theme, language |
| 4 | [AutoPot](wiki_en#4-autopot-poe-2) | Automated flask usage and vitals overlay |
| 5 | [Radar](wiki_en#5-radar-poe-2) | Map overlay, entity tracking, pathfinding |
| 6 | [Smoother](wiki_en#6-smoother) | Game performance patches and visual mods |
| 7 | [AutoCraft](wiki_en#7-autocraft-still-in-development) | Automated item crafting with mod matching |
| 8 | [HealthBars](wiki_en#8-healthbars) | Entity HP/ES bar overlay |
| 9 | [Atlas](wiki_en#9-atlas) | Atlas tree overlay and navigation |
| 10 | [Hotkeys](wiki_en#10-hotkeys-custom-hotkeys) | Advanced macro and automation system |
| 11 | [Launcher](wiki_en#11-launcher-limited-user) | Sandboxed game launching |
| 12 | [Logs](wiki_en#12-logs) | Application event monitoring |
| 13 | [Follow Bot](wiki_en#13-follow-bot) | Automatic player following |
| 14 | [Debug](wiki_en#14-debug-poe-2) | Low-level memory inspection tools |
| 15 | [Plugins](wiki_en#15-plugins) | Native C++ plugin management |

---

## Feature Overview

| Feature | Description | Game Support |
|:--------|:------------|:-------------|
| **Trade Automation** | Real-time WebSocket live search, manual bulk buy, auto-stash | PoE 1 and PoE 2 |
| **Radar Overlay** | Map overlay with entity tracking, pathfinding, icon customization | PoE 2 |
| **AutoPot** | Automated flask usage with 7 modes, vitals overlay, auto-disconnect | PoE 2 |
| **HealthBars** | Customizable HP/ES bars over entities with per-rarity configuration | PoE 2 |
| **Follow Bot** | Automatic player following with A* pathfinding and item pickup | PoE 2 |
| **Map Clear Bot** | Autonomous map clearing with coverage planning and combat | PoE 2 |
| **AutoCraft** | Automated crafting with mod matching and currency management | PoE 2 |
| **Smoother** | Game file patching for performance optimization | PoE 1 and PoE 2 |
| **Atlas Overlay** | Atlas tree visualization with search, pathfinding, and groups | PoE 2 |
| **Custom Hotkeys** | Advanced macro system with conditions, chains, and auto-aim | PoE 2 |
| **Plugin System** | Native C++ DLL plugin SDK (v4) with full game data access | PoE 2 |
| **Launcher** | Limited Windows user management for sandboxed game launching | PoE 1 and PoE 2 |

---

## Technical Details

| Spec | Value |
|:-----|:------|
| **Overlay** | DirectX 11 + ImGui |
| **Theme** | Fluent Design (4 themes: Dark, Light, Blue, Midnight) |
| **Localization** | 11 languages |
| **Plugin SDK** | Version 4 (43 bridge functions) |
| **Scanner Modes** | Memory Scanner (PoE 2) / WGC Visual Scanner (PoE 1 and PoE 2) |
