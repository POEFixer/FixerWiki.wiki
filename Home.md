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

## Feature Overview

| Feature | Description | Game Support |
|:--------|:------------|:-------------|
| **Trade Automation** | Real-time WebSocket live search, manual bulk buy, auto-stash | PoE 1 and PoE 2 |
| **Radar Overlay** | Map overlay with entity tracking, pathfinding, icon customization | PoE 2 |
| **AutoPot** | Automated flask usage with 7 modes, vitals overlay, auto-disconnect | PoE 2 |
| **HealthBars** | Customizable HP/ES bars over entities with per-rarity configuration | PoE 2 |
| **Follow Bot** | Automatic player following with A* pathfinding and item pickup | PoE 2 |
| **Map Clear Bot** | Autonomous map clearing with coverage planning and combat | PoE 2 |
| **AutoCraft** | Automated crafting with mod matching and currency management | PoE 1 and PoE 2 |
| **Smoother** | Game file patching for performance optimization | PoE 1 and PoE 2 |
| **Atlas Overlay** | Atlas tree visualization with search, pathfinding, and groups | PoE 2 |
| **Custom Hotkeys** | Advanced macro system with conditions, chains, and auto-aim | PoE 2 |
| **Plugin System** | Native C++ DLL plugin SDK (v4) with full game data access | PoE 2 |
| **Launcher** | Limited Windows user management for sandboxed game launching | PoE 1 and PoE 2 |

---

## Technical Details

| Spec | Value |
|:-----|:------|
| **Build** | MSVC v143, C++20, x64 Release |
| **Overlay** | DirectX 11 + ImGui |
| **Theme** | Fluent Design (4 themes: Dark, Light, Blue, Midnight) |
| **Localization** | 11 languages |
| **Plugin SDK** | Version 4 (43 bridge functions) |
| **Scanner Modes** | Memory Scanner (PoE 2) / WGC Visual Scanner (PoE 1 and PoE 2) |
