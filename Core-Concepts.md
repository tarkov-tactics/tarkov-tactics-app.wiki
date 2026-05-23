# Core Concepts

The Tarkov-Tactics app is built around three fundamental concepts that work together to generate personalized raid recommendations.

## Goals (Long-Term Objectives)

Goals are static, predefined progression paths that map all requirements against the player's current state to compute a prioritized list of open tasks.

### Planned Goals (Prioritized)

#### 🏆 Prestige Level (MVP)
- **Target**: All requirements for Prestige 1–6
- **Data Source**: Requirements pulled from wiki and stored locally until public API available
- **Current Focus**: Primary goal for MVP development

#### 📦 Kappa Container
- **Target**: Completion of all trader quest lines and all Collector items
- **Complexity**: High - requires complete quest line mapping

#### 📚 Story Endings
- **Target**: Branching quest paths for BEAR/USEC endings
- **Feature**: Player-selectable story path preference

#### 🔓 Lightkeeper Unlock
- **Target**: Complex quest chain with highly specific dependencies
- **Complexity**: Very High - intricate prerequisite system

---

## Vibes (Raid Mode)

The Vibe represents the player's short-term intent for the next raid, influencing map selection, POI weighting, and loadout budget.

### 💰 Loot Run
- **Focus**: Safe container routes, high item-value-per-slot
- **Map Preference**: Low PMC density, goon maps avoided
- **Loadout**: Budget gear to minimize risk
- **POI Selection**: High-value items, minimal key requirements

### ⚔️ PvP / Mixed  
- **Focus**: Maximum quest progress efficiency regardless of risk
- **Map Preference**: High quest objective density
- **Loadout**: Meta gear based on available trader levels
- **POI Selection**: Boss encounters acceptable, quest objectives prioritized

### 👹 Boss Rush
- **Focus**: Actively hunting specific bosses or all bosses
- **Map Preference**: Optimized by boss spawn chance
- **Loadout**: Tailored to specific boss types and their weapons
- **POI Selection**: Boss locations primary, quest items at boss POIs secondary

---

## Next Raid Dashboard

The app's primary output format - a scannable, single-column interface containing everything needed for the next raid.

### Dashboard Components

#### 🗺️ Map Recommendation
- **Content**: Specific map with reasoning
- **Logic**: Why this map is optimal for active Goal + Vibe combination
- **Context**: Current quest objectives and player progression

#### 🔫 Loadout Suggestion
- **Weapon**: Optimized for budget and trader levels
- **Armor**: Risk-appropriate protection level  
- **Rig**: Storage optimized for expected loot
- **Budget**: Vibe-dependent spending limits

#### 📍 Prioritized POIs (3-5 locations)
- **Coordinates**: Exact positions for navigation
- **Loot Expectations**: Expected item types and values
- **Access Requirements**: Key needs and alternatives
- **Risk Assessment**: Boss spawns, PMC frequency

#### 🎯 Item Watchlist
- **Priority Items**: "Watch out for these items"
- **Sorting**: Priority score based on active goal
- **Context**: Why each item matters for progression

#### ⚠️ Risk Indicators
- **Boss Spawn Chance**: Per POI and map-wide
- **Key Requirements**: Must-have vs. optional keys
- **PMC Frequency**: Historical player density data

---

## Integration Points

### Goal ↔ Vibe Interaction
- **Loot Run + Prestige**: Focus on safe rouble farming and hideout items
- **PvP + Prestige**: Aggressive quest completion regardless of survival rate  
- **Boss Rush + Prestige**: Target bosses that drop required quest items

### Dynamic Priority Scoring
- **Goal Weight**: How important is this item for the active goal?
- **Vibe Modifier**: Does current vibe make this more/less accessible?
- **Player State**: Current skill levels, trader access, key ownership

### Real-Time Adaptation
- **Wipe Events**: Full state reset and re-prioritization
- **Prestige Events**: Partial reset with skill retention rules
- **API Updates**: Live quest completion sync via TarkovTracker