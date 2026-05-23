# Tarkov-Tactics — Research Summary & Product Definition

> Version 1.2 — May 2026

---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. App Description](#2-app-description)
  - [2.1 Core Concepts](#21-core-concepts)
- [3. Ecosystem Research](#3-ecosystem-research)
  - [3.1 TarkovTracker.org — Player Progress API](#31-tarkovtrackerorg--player-progress-api)
  - [3.2 tarkov.dev GraphQL API — Game Data](#32-tarkovdev-graphql-api--game-data)
  - [3.3 Open-Source Tools — Re-Use & Fork Candidates](#33-open-source-tools--re-use--fork-candidates)
- [4. Data Availability — Full Overview](#4-data-availability--full-overview)
- [5. Technical Architecture (High-Level)](#5-technical-architecture-high-level)
  - [5.1 Data Flow](#51-data-flow)
  - [5.2 Wipe & Prestige State Management](#52-wipe--prestige-state-management)
  - [5.3 Core Components](#53-core-components)
- [6. Prestige System — Current State](#6-prestige-system--current-state)
- [7. Open TODOs & Research Tasks](#7-open-todos--research-tasks)
  - [7.1 Critical Path (pre-MVP)](#71-critical-path-pre-mvp)
  - [7.2 Blitz.gg Electron Extraction](#72-blitzgg-electron-extraction-high-value-separate-stream)
  - [7.3 Mid-Term (post-MVP)](#73-mid-term-post-mvp)
  - [7.4 Open Architecture Decisions](#74-open-architecture-decisions)
- [8. Explicit Out-of-Scope](#8-explicit-out-of-scope)
- [Changelog](#changelog)

---

## 1. Executive Summary

Tarkov-Tactics is a companion app for Escape from Tarkov (EFT) players. The app analyzes the player's current progression and generates a concrete, actionable raid plan before each raid — tailored to a defined long-term goal (Goal) and the player's current mood (Vibe).

**Project Scope**: This is a hobby project focused on technical exploration and personal use. External API dependencies are known and accepted risks. The project does not aim for commercial viability or competitive market positioning.

**Core USP vs. existing tools:**

- TarkovTracker and RatScanner provide excellent progress data and item priorities, but no raid planning
- Tarkov-Tactics connects this data with Vibe selection, loadout recommendations, and concrete POI routes
- The result: a "Next Raid Dashboard" — map, loadout, 3–5 POIs, item watchlist — ready in 30 seconds

**First release target:** Goal = reach Prestige level, 3 Vibes (Loot Run, PvP/Mixed, Boss Rush)

---

## 2. App Description

### 2.1 Core Concepts

#### Goals (Long-Term Objectives)

Goals are static, predefined progression paths. The app maps all requirements of a goal against the player's current state and computes a prioritized list of open tasks.

Planned Goals (prioritized):

- **Prestige Level (MVP):** All requirements for Prestige 1–6. Requirements are pulled from the wiki and stored locally until a public API endpoint is available.
- **Kappa Container:** Completion of all trader quest lines, all Collector items
- **Story Endings:** Branching quest paths for BEAR/USEC endings (player-selectable)
- **Lightkeeper Unlock:** Complex quest chain with highly specific dependencies

#### Vibes (Raid Mode)

The Vibe represents the player's short-term intent for the next raid. It influences map selection, POI weighting, and loadout budget.

- **Loot Run:** Focus on safe container routes, high item-value-per-slot, low PMC density preferred. Budget loadout. Goon maps avoided.
- **PvP / Mixed:** Maximum quest progress efficiency regardless of risk. Meta loadout based on available trader levels. Boss encounters acceptable.
- **Boss Rush:** Actively hunting a specific boss or all bosses. Map selection optimized by boss spawn chance. Loadout tailored to boss type. Quest items at boss POIs shown as secondary objective.

#### Next Raid Dashboard

The app's primary output format. A scannable, single-column dashboard containing:

- Map recommendation with reasoning (why this map is optimal for the active Goal + Vibe)
- Loadout suggestion (weapon, armor, rig, budget) — based on available trader levels
- 3–5 prioritized POIs with coordinates and loot expectations
- Item watchlist: "Watch out for these items" — sorted by priority score for the active goal
- Risk indicator per POI (boss spawn chance, key requirement, PMC frequency)

---

## 3. Ecosystem Research

### 3.1 TarkovTracker.org — Player Progress API

TarkovTracker.org is the primary data source for player progression. The Nuxt 4 + Supabase rewrite (GPL-3.0) is actively maintained with near-daily commits and 90+ releases.

#### Available API Data (via token)

- **Quest status:** completed / failed / objectives — granular objective-level tracking
- **Hideout status:** which stations are built and at what level
- **Prestige status:** since v1.20 (March 2026) — prestige history and management
- **Player level:** PMC level — but NOT auto-synced via TarkovMonitor
- **Rate limiting:** headers on every response since v1.36.0 — production-ready

#### What the API does NOT provide

- Skill levels (Strength, Endurance, Charisma) — not present in game logs
- K/D ratio or survival rate — not logged
- Stash inventory / key ownership
- Recommendation engine (exists only in the frontend, not as an API endpoint)

#### TarkovMonitor Integration

TarkovMonitor (C#, Windows) reads EFT log files and pushes changes to the TarkovTracker API automatically. This keeps quest completions in sync in real time. Hideout upgrades and PMC level are not logged.

#### Dashboard Recommendations (v1.23.0, March 2026)

TarkovTracker has had its own recommendation feature in the dashboard since March 2026. This is NOT available via API, but the algorithm is readable in the public GPL-3.0 source: critical-path calculation for Kappa tasks with confidence rating and pace dampening. This algorithm can be re-implemented analogously for the Prestige path.

---

### 3.2 tarkov.dev GraphQL API — Game Data

The central data source for all static game information. Public, no authentication required. Rate limit ~60 req/min (enforced at Cloudflare level — plan for exponential backoff on burst requests during cache population). Runs on Cloudflare Workers.

#### Available Data for Tarkov-Tactics

| Data Type | GraphQL Query | Relevant For |
|-----------|---------------|--------------|
| Tasks / Quests | `tasks { objectives { type items maps } }` | Item requirements, map assignment, dependency graph |
| Hideout requirements | `hideoutStations { levels { itemRequirements } }` | Prestige gap calculation |
| Item prices (live) | `items { avg24hPrice width height }` | Slot value for loot run score |
| Map + POI data | `maps { lootContainers lootLoose locks bosses extracts }` | Basis for POI engine |
| Boss spawns | `maps { bosses { spawnChance spawnLocations escorts } }` | Risk score + Boss Rush Vibe |
| Locked rooms / keys | `maps { locks { key position } accessKeys }` | Key requirement per POI |
| Item usage | `items { usedInTasks receivedFromTasks }` | Priority score calculation |
| Achievements | `achievements { playersCompletedPercent }` | Indirect skill level proxy |
| Player levels / skills | `skills playerLevels` | Prestige requirement reference |

#### Key Limitations

- **Container loot chances:** Spawn probability per item in a specific container is NOT in the API. Loot pools are BSG-internal. Workaround: community-curated loot tier tables per container type.
- **Map data granularity:** `lootContainers` provides type + position, but no item distribution. `lootLoose` provides items + position. Useful as a density metric, not as an exact spawn chance.

---

### 3.3 Open-Source Tools — Re-Use & Fork Candidates

#### tarkov-weapon-optimizer (MIT)

- **Repo:** [github.com/AhaiMk01/tarkov-weapon-optimizer](https://github.com/AhaiMk01/tarkov-weapon-optimizer) — actively maintained, latest release v0.2.2
- **Stack:** React + TypeScript + Vite, HiGHS Linear Programming Solver via WebAssembly — fully client-side
- **Functionality:** Optimizes weapons by ergo, recoil, and price with configurable constraints (budget, min ergo, max recoil). Data source: tarkov.dev GraphQL
- **For us:** Fork + URL parameter extension (`?weapon=ak74&budget=50000&traderLevel=3`). Alternative: embed WASM solver directly in the app as an npm package.
- **Deep link status:** No native URL parameter standard exists. Requires fork + extension.

#### RatScanner Priority Algorithm (MIT)

- **Source:** Open PR in the RatScanner repo: [RatScanner/RatScanner#746](https://github.com/RatScanner/RatScanner/pull/746) (December 2025)
- **Algorithm:** Task priority: 30–50 pts (immediately needed), 5–20 pts (future task). Hideout priority: 10–25 pts. Kappa bonus, high-value bonus.
- **For us:** Directly portable as the base for the item priority engine. Will be extended with goal context (prestige-specific weighting).

#### tarkovtracker-org Ecosystem

- **TarkovTracker.org repo:** GPL-3.0 — recommendation algorithm readable and re-implementable from source
- **tarkovdata:** Community-maintained quest/hideout JSON data as fallback/supplement
- **tarkov-data-overlay:** MIT, TypeScript — overlay framework built on tarkov.dev

---

## 4. Data Availability — Full Overview

| Data Needed | Source | Availability | Notes |
|-------------|--------|--------------|-------|
| Quest status (completed/failed) | TarkovTracker.org API | ✅ Via token | Objective-level granularity |
| Hideout status | TarkovTracker.org API | ✅ Via token | Station + level |
| Prestige status | TarkovTracker.org API | ✅ Via token | Since v1.20, March 2026 |
| Player level | TarkovTracker.org API | ✅ Via token | Not auto-synced via Monitor |
| Quest data (items, maps, prereqs) | tarkov.dev GraphQL | ✅ Public | Complete |
| Hideout requirements | tarkov.dev GraphQL | ✅ Public | Complete |
| Item prices (flea) | tarkov.dev GraphQL | ✅ Public | 5-minute updates |
| Map data, container positions | tarkov.dev GraphQL | ✅ Public | x/y/z coordinates |
| Boss spawn chances + locations | tarkov.dev GraphQL | ✅ Public | Per spawn location |
| Locked room keys | tarkov.dev GraphQL | ✅ Public | Key item + position |
| Skill levels (Str/End/Cha) | No API | ❌ Manual input required | Not in game logs |
| Survival rate / K/D | No API | ❌ Not available | Not logged — manual proxy needed |
| Container loot chances | Community data | ⚠️ Partial | Curated, not live |
| Task recommendations | No API endpoint | ❌ Build ourselves | Port algo from TT source |
| Item priority score | No API endpoint | ❌ Build ourselves | Port RatScanner algo |
| Community loadouts | No data source | ❌ Curated | Own template DB |
| Stash inventory (keys, items) | Blitz.gg (TODO) | ⚠️ Partial | Electron extraction — TODO |
| Weapon attachments in stash | Blitz.gg (TODO) | ⚠️ Partial | Electron extraction — TODO |

---

## 5. Technical Architecture (High-Level)

### 5.1 Data Flow

The app has three data layers:

- **Live data (on app start):** TarkovTracker.org API → quest status, hideout, prestige, level
- **Cached game data (daily refresh):** tarkov.dev GraphQL → all items, tasks, maps, bosses, hideout definitions
- **Static goal database (wipe-bound):** Pre-computed item priority scores and POI scores per goal — deployed as a JSON file

---

### 5.2 Wipe & Prestige State Management

Both wipes and prestige events fully or partially reset player state. The app must manage this state explicitly.

#### Trigger Events

- **Wipe:** Full reset — all quest states, hideout, level, and skills are reset. TarkovTracker updates automatically, but the app must invalidate cached priority scores and guide the user through a re-onboarding flow (re-enter skill levels, re-confirm goal).
- **Prestige:** Partial reset — quest states and level are reset; prestige history is preserved. Skills are partially retained depending on prestige level (Prestige 5/6: transfer mechanic not yet fully specified by BSG). TarkovTracker reflects the new state, but the app must explicitly ask: "Did you just prestige?" to handle state correctly.

#### User Flows

- **Prestige event flow:** User triggers manually in the app ("I just prestiged") → app fetches fresh TarkovTracker state → shows delta (what was reset) → prompts skill level re-entry → updates gap calculation.
- **Wipe event flow:** App detects full quest reset via TarkovTracker API comparison → shows wipe banner → user confirms → full state reset including manually entered skill levels.
- **Automatic detection (optional):** If the TarkovTracker API reports a significant drop in quest completion count (>50% of previously completed tasks now not completed), the app can proactively surface a wipe prompt.

---

### 5.3 Core Components

#### Item Priority Engine

Computes a priority score for each item type per goal via a daily cron job, using tarkov.dev data. Based on the ported [RatScanner algorithm](https://github.com/RatScanner/RatScanner/pull/746) + re-implemented TarkovTracker critical-path logic. Output: static JSON DB, cached, wipe-persistent.

- **Input:** tarkov.dev tasks, hideout requirements, item data
- **Algorithm:** Task proximity score (immediate vs. future), hideout requirement score, goal-specific multiplier
- **Output:** `{ itemId, goalId, priorityScore, reason: [taskIds] }`

#### POI Score Engine

Computes a weighted score per POI (loot container cluster) for each map, based on:

- Item density × priority score of contained items
- Key requirement (does the player own the key? bonus if yes, penalty if no)
- Boss spawn chance (positive for Boss Rush Vibe, negative for Loot Run Vibe)
- Goon spawn chance (always negative for Loot Run Vibe — map-level filter)
- Risk score = boss spawn chance × escort count × goon chance (map-aggregated)

#### Vibe Router

Takes goal gaps + vibe selection and produces the Next Raid Dashboard:

- **Loot Run:** Maps filtered by risk score < threshold, top POIs by item density × priority
- **PvP / Mixed:** Maps ranked by highest quest objective density, no risk filtering
- **Boss Rush:** Maps filtered by boss spawn chance > threshold, loadout optimized for boss type

#### Loadout Generator

Based on a fork of tarkov-weapon-optimizer (v2.3.0). Constraints derived from player state:

- **Budget:** based on vibe (Loot Run = low, PvP = high)
- **Trader level:** derived from TarkovTracker quest progress (which trader loyalty level is reachable)
- **Weapon pool:** filtered to unlocked weapons (trader level × loyalty requirements from tarkov.dev)
- **Stash integration (TODO Blitz.gg):** if available, attachments from stash are prioritized

#### Skill Level Tracking (Manual)

Since no API provides skill levels, the app includes a manual input screen. One-time entry of Strength, Endurance, and Charisma — stored locally and fed into the prestige gap calculation. On prestige or wipe events, the user is prompted to re-enter values.

---

## 6. Prestige System — Current State

> **Primary reference:** [escapefromtarkov.fandom.com/wiki/Prestige](https://escapefromtarkov.fandom.com/wiki/Prestige) — this wiki is the authoritative source for prestige requirements and overrides all other sources in case of conflict.

The prestige system has expanded multiple times since launch and is actively being rebalanced by BSG. As of May 2026 there are 6 prestige levels. The level requirement was reduced from 55 to 47 in patch 1.0.2.0 (February 2026), applying from Prestige 5 onwards.

| Requirement | Prestige 1 | Prestige 2 | Prestige 3 | Prestige 4 | Prestige 5 | Prestige 6 |
|-------------|------------|------------|------------|------------|------------|------------|
| PMC Level | 25 | 30 | 35 | 40 | 47 | 47 |
| Required Quest | New Beginning (Prestige 1) | New Beginning (Prestige 2) | New Beginning (Prestige 3) | New Beginning (Prestige 4) | New Beginning (Prestige 5) | New Beginning (Prestige 6) |
| Additional Quests | — | Complete Tour | Complete Tour, Complete Falling Skies | Complete Tour, Obtain the Ticket from Tarkov | Collector, Complete Tour, Complete They Are Already Here, Obtain the Ticket from Tarkov | Collector, Complete The Ticket |
| Strength | — | 10 | 10 | 15 | 20 | 20 |
| Endurance | — | 10 | 10 | 15 | 20 | 20 |
| Charisma | — | 7 | 7 | 12 | 20 | 20 |
| Intelligence Center | Level 1 | Level 1 | Level 1 | Level 1 | Level 2 | Level 2 |
| Security | Level 2 | Level 2 | Level 2 | Level 2 | Level 3 | Level 3 |
| Rest Space | Level 2 | Level 2 | Level 2 | Level 2 | Level 3 | Level 3 |
| Roubles in Stash | 10,000,000 | 15,000,000 | 15,000,000 | 15,000,000 | 20,000,000 | 20,000,000 |

> **Note:** Prestige requirements are patch-volatile — BSG has rebalanced them multiple times and has announced further changes, including PvE integration. The app requires a clear update mechanism for this static data after each relevant patch. The wiki is the sole authoritative source; do not adopt assumptions from third-party sources.

---

## 7. Open TODOs & Research Tasks

### 7.1 Critical Path (pre-MVP)

1. **Verify TarkovTracker.org API:** Test token creation via tarkovtracker.org/settings, document `GET /progress` response structure (especially objective granularity and the prestige object)
2. **tarkov.dev GraphQL exploration:** Verify `lootContainers` + `lootLoose` response structure — which items are actually available per position? Is the granularity sufficient for POI scoring?
3. **Update prestige requirements:** Verify against current wiki ([escapefromtarkov.fandom.com/wiki/Prestige](https://escapefromtarkov.fandom.com/wiki/Prestige) is the authoritative source). Document skill transfer mechanics for Prestige 5+6 fully once BSG finalizes them.
4. **Reverse-engineer TarkovTracker recommendation algorithm:** Analyze source code (tarkovtracker-org/TarkovTracker, GPL-3.0) — document composables/stores for critical path and task priority
5. **Fork tarkov-weapon-optimizer:** Fork repo (v2.3.0), define and implement URL parameter schema (`?weapon=`, `&budget=`, `&traderLevel=`, `&minErgo=`)
6. **Implement wipe/prestige detection:** Define quest completion delta logic against the TarkovTracker API; design user flow for manual prestige reporting

### 7.2 Blitz.gg Electron Extraction (High Value, Separate Stream)

7. **Analyze Blitz.gg Electron app:** Open DevTools, trace IPC messages, identify local data paths (SQLite, JSON)
8. **Identifiable data points:** Stash inventory (keys, quest items, attachments), player stats (survival rate, skills, level), trader loyalty levels
9. **Implement extraction:** If data path is identifiable → local file read. If IPC → Electron hook or named pipe. Privacy: all data stays local.

Expected impact: would close the largest data gaps (skill levels, key ownership, stash items for loadout optimization). Definitely worth the effort.

### 7.3 Mid-Term (post-MVP)

10. **Community loadout templates:** Curated JSON file with loadout templates per vibe and trader level bracket. Basis: meta-analysis from Tarkov Reddit and own experience.
11. **Survival rate / skill proxy:** Use achievements from tarkov.dev (`playersCompletedPercent`) to estimate player skill. Alternative: manual skill slider in app (Beginner / Intermediate / Veteran) → risk multiplier.
12. **Implement additional goals:** Kappa Container, Story Endings, Lightkeeper — each with its own goal database and critical path logic
13. **Upstream contribution to tarkov.dev:** Propose a loadout schema or prestige milestone object in the tasks schema — post-MVP only, avoid on the critical path
14. **Goon tracking integration:** tarkov.dev has a `GoonReport` type with map + timestamp. For Loot Run Vibe: incorporate current goon position into the risk score.

### 7.4 Open Architecture Decisions

15. **API Choice - TarkovTracker.org only:** This project exclusively uses the TarkovTracker.org API (Nuxt 4 + Supabase rewrite). The legacy TarkovTracker.io API is not considered. All references to "TarkovTracker API" in this document refer to the .org version.
16. **Deployment model:** Web app (React/Nuxt) vs. Electron desktop app. Electron enables direct local file access (Blitz.gg integration). Web app is simpler to deploy.
17. **Data persistence:** Player-specific data (skill levels, manually tracked values) stored locally (localStorage / Electron Store) or in own backend DB?
18. **Prestige data update mechanism:** Static JSON file in repo (manually maintained from wiki) or dynamically scraped from the EFT wiki? Define wipe update process and prestige rebalancing process. **Wiki ([escapefromtarkov.fandom.com/wiki/Prestige](https://escapefromtarkov.fandom.com/wiki/Prestige)) is always the authoritative source.**

---

## 8. Explicit Out-of-Scope

The following features are deliberately not being built — they already exist and should be consumed, not re-implemented:

- **Quest tracking UI:** TarkovTracker.org handles this fully. Tarkov-Tactics reads only.
- **Item stash tracking:** TarkovTracker + TarkovMonitor handle this. No own stash management.
- **Interactive maps:** No self-hosted maps. Use tarkov.dev maps as links/embeds; own POI layer as text overlay only.
- **Live flea market tracker:** tarkov.dev provides prices. No own price database.
- **TarkovTracker fork:** Do not fork. Use as a data provider only.
- **Memory reads / cheat proximity:** No in-game memory reads. Log files only (TarkovMonitor pattern) and external APIs.
- **PvE mode:** Out-of-scope for this hobby project.
- **Monetization features:** Not applicable for this hobby project.

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| v1.3 | May 2026 | Updated prestige requirements table with current data, clarified TarkovTracker.org API decision, corrected tarkov-weapon-optimizer version info, added hobby project scope clarification |
| v1.2 | May 2026 | Translated to English, reformatted for GitHub |
| v1.1 | May 2026 | Prestige table updated to 6 levels (source: wiki), level requirements corrected (25–47 per level), rouble requirements corrected, tarkov-weapon-optimizer corrected to v2.3.0/57 stars, RatScanner PR directly linked, wipe/prestige state management concept added, PvE explicitly documented as out-of-scope |
| v1.0 | May 2026 | Initial version |
