# Prestige System

Comprehensive documentation of the Escape from Tarkov Prestige system, requirements, and integration strategy for Tarkov-Tactics.

## System Overview

**Primary Reference**: [escapefromtarkov.fandom.com/wiki/Prestige](https://escapefromtarkov.fandom.com/wiki/Prestige)  
**Authority**: This wiki is the **authoritative source** and overrides all other sources in case of conflict  
**Current State**: 6 prestige levels available as of May 2026

> **Important**: Prestige requirements are **patch-volatile**. BSG has rebalanced them multiple times and has announced further changes. The app requires a clear update mechanism after each relevant patch.

## Current Requirements Table

| Requirement | Prestige 1 | Prestige 2 | Prestige 3 | Prestige 4 | Prestige 5 | Prestige 6 |
|-------------|------------|------------|------------|------------|------------|------------|
| **PMC Level** | 25 | 30 | 35 | 40 | 47* | 47* |
| **Required Quest** | New Beginning (P1) | New Beginning (P2) | New Beginning (P3) | New Beginning (P4) | New Beginning (P5) | New Beginning (P6) |
| **Additional Quests** | — | Complete Tour | Complete Tour + Complete Falling Skies | Complete Tour + Obtain the Ticket from Tarkov | Collector + Complete Tour + Complete They Are Already Here + Obtain the Ticket from Tarkov | Collector + Complete The Ticket |
| **Strength** | — | 10 | 10 | 15 | 20 | 20 |
| **Endurance** | — | 10 | 10 | 15 | 20 | 20 |
| **Charisma** | — | 7 | 7 | 12 | 20 | 20 |
| **Intelligence Center** | Level 1 | Level 1 | Level 1 | Level 1 | Level 2 | Level 2 |
| **Security** | Level 2 | Level 2 | Level 2 | Level 2 | Level 3 | Level 3 |
| **Rest Space** | Level 2 | Level 2 | Level 2 | Level 2 | Level 3 | Level 3 |
| **Roubles in Stash** | 10,000,000 | 15,000,000 | 15,000,000 | 15,000,000 | 20,000,000 | 20,000,000 |

**\* Level Requirement Reduction**: Originally 55, reduced to 47 in patch 1.0.2.0 (February 2026), applying from Prestige 5 onwards.

---

## Requirement Analysis

### Quest Dependencies

#### Core Quest Chain
All prestige levels require the **"New Beginning"** quest specific to that prestige level. These are sequential and cannot be skipped.

#### Additional Quest Requirements

**Prestige 2+**: "Complete Tour"  
- **Type**: Trader quest chain completion  
- **Complexity**: Moderate - requires specific trader loyalty levels

**Prestige 3+**: "Complete Falling Skies"  
- **Type**: Story quest  
- **Dependencies**: Multiple prerequisite quests, specific map objectives

**Prestige 4+**: "Obtain the Ticket from Tarkov"  
- **Type**: Multi-stage quest with item requirements  
- **Complexity**: High - requires rare item collection

**Prestige 5+**: "Collector" + "Complete They Are Already Here"  
- **Collector**: **Extremely complex** - requires ALL Collector items (Kappa prerequisite)  
- **They Are Already Here**: High-difficulty quest chain  
- **Impact**: Prestige 5+ effectively requires Kappa completion

**Prestige 6**: "Complete The Ticket"  
- **Type**: Final story quest  
- **Dependencies**: All previous prestige quest requirements

### Skill Requirements

#### Progression Pattern
```
Prestige 1: No skill requirements
Prestige 2-3: Entry level (STR/END 10, CHA 7)
Prestige 4: Intermediate (STR/END 15, CHA 12)  
Prestige 5-6: Maximum (STR/END/CHA 20)
```

#### Skill Leveling Strategy
**Problem**: No API provides skill levels; manual tracking required  
**Solution**: App includes skill entry + progression tracking

**Estimated Time Investment**:
- **STR/END 20**: ~200-300 raids with focused training
- **CHA 20**: ~150-250 raids with insurance/trading focus  
- **Combined**: 6-12 months of regular play depending on focus

#### Skill Transfer Mechanics (Prestige 5+)
**Current Status**: Transfer mechanics **not yet fully specified** by BSG  
**Known**: Some skills partially retained, exact formula TBD  
**App Strategy**: Plan for manual re-entry, adapt when BSG clarifies

### Hideout Requirements

#### Station Progression
**Lower Prestige (1-4)**: Basic stations (Level 1-2)  
**Higher Prestige (5-6)**: Advanced stations (Level 2-3)

**Critical Stations**:
- **Intelligence Center 2**: Requires significant Bitcoin Farm investment
- **Security 3**: High-tier materials and dependencies  
- **Rest Space 3**: Luxury upgrade with expensive requirements

#### Estimated Material Costs
```
Intelligence Center 1→2: ~15M roubles in materials
Security 2→3: ~8M roubles in materials  
Rest Space 2→3: ~12M roubles in materials
Total Advanced Hideout: ~35M roubles
```

### Currency Requirements

#### Rouble Thresholds
```
Prestige 1: 10M (achievable with moderate farming)
Prestige 2-4: 15M (requires focused money-making)
Prestige 5-6: 20M (significant time investment)
```

**Optimization Strategy**: Loot Run vibes prioritize rouble-efficient items when prestige goal is active.

---

## Integration with Tarkov-Tactics

### Goal Engine Integration

**Prestige Goal Definition Structure**:
- **Goal Identification**: Unique identifiers for each prestige level with descriptive names
- **Requirement Mapping**: Convert prestige requirements into system-compatible requirement objects
- **Priority Assignment**: Different priority levels for PMC level (high), quests/skills/hideout (medium), currency (low)
- **Dependency Tracking**: Quest prerequisite chains and hideout station dependencies

**Requirement Processing**:
- **PMC Level**: Direct comparison with current player level
- **Quest Requirements**: Map to quest completion tracking with dependency analysis
- **Skill Requirements**: Manual input validation against target levels
- **Hideout Requirements**: Station level tracking with material cost calculations  
- **Currency Requirements**: Rouble amount validation (manual input)

### Gap Analysis Requirements

**Analysis Process**:
- **Current State Assessment**: Compare player progression against prestige requirements
- **Gap Identification**: Calculate missing requirements for target prestige level
- **Priority Scoring**: Weight gaps by completion difficulty and prerequisite dependencies
- **Time Estimation**: Estimate raid/time investment required per gap

**Gap Types and Processing**:
- **Level Gaps**: Direct comparison with PMC level requirements
- **Quest Gaps**: Check completion status and identify incomplete prerequisite chains
- **Skill Gaps**: Compare manual skill inputs against target levels with training estimates
- **Hideout Gaps**: Station level analysis with material cost calculations and dependencies
- **Currency Gaps**: Rouble amount validation with earning rate estimates

**Output Requirements**: Prioritized gap list with completion estimates and reasoning

### Item Priority Bonuses

**Prestige-Specific Scoring Enhancements**:
- **Direct Requirements**: 50 bonus points for items directly required by prestige objectives
- **Quest Chain Items**: 25 bonus points for items needed by prestige-required quests
- **Hideout Materials**: 15 bonus points per station that uses the item for prestige-required upgrades
- **Skill Training Aids**: 20 bonus points for items that facilitate skill level progression

**Skill Training Item Categories**:
- **Strength Training**: Combat stimulants, heavy equipment for carrying practice
- **Endurance Training**: Endurance boosters, mobility enhancement items  
- **Charisma Training**: Social items for trader relationship building (moonshine, vodka)
- **Multi-Skill Items**: Items that support multiple skill development approaches

**Bonus Calculation Approach**: Cumulative scoring where items supporting multiple prestige aspects receive combined bonuses

---

## Vibe Adaptations for Prestige

### Loot Run + Prestige
**Focus**: Safe rouble farming + prestige-specific items  
**Map Selection**: High ₽/hour potential + low risk  
**POI Priority**: Valuable items + hideout materials

**POI Scoring Enhancements**:
- **Base Loot Run Scoring**: Standard safety and rouble efficiency calculations
- **Prestige Relevance Multiplier**: 1.5x score boost for POIs containing prestige-required items
- **Material Priority**: Extra weighting for hideout upgrade materials needed for prestige
- **Quest Item Bonus**: Priority boost for locations containing prestige quest requirements

**Relevance Detection**: Items are prestige-relevant if they appear in hideout upgrade materials or quest item requirements for current prestige gaps

### PvP + Prestige  
**Focus**: Aggressive quest completion for prestige requirements  
**Risk**: Accept high risk for quest efficiency  
**Priority**: Critical path quests blocking prestige progression

### Boss Rush + Prestige
**Focus**: Bosses that drop prestige-required items  
**Strategy**: Target bosses with quest-relevant loot tables  
**Optimization**: Boss selection based on prestige quest needs

---

## Data Management

### Requirement Updates
**Update Management Process**:
- **Change Detection**: Compare current stored requirements against authoritative wiki data
- **Delta Analysis**: Identify specific requirement changes (level adjustments, new quests, etc.)
- **User Notification**: Alert users when prestige requirements change due to game updates
- **Data Migration**: Update stored requirement definitions while preserving player progress

**Update Sources and Process**:
- **Primary Source**: EFT Wiki prestige page as authoritative reference
- **Validation**: Cross-reference multiple sources when changes are detected
- **Manual Review**: Human verification for significant requirement changes
- **Rollout Strategy**: Staged deployment of requirement updates with user confirmation

### Skill Tracking
**Manual Skill Management Requirements**:
- **Progress History**: Track skill level changes over time with timestamps
- **Training Plans**: Generate skill development strategies based on prestige gaps
- **Time Estimates**: Calculate expected training time based on skill type and target levels
- **Method Recommendations**: Suggest optimal training approaches per skill type

**Skill Planning Features**:
- **Gap Analysis**: Compare current skill levels against prestige requirements
- **Priority Scoring**: Weight skills by prestige blocking potential and training difficulty
- **Training Methods**: Skill-specific recommendations (combat for strength, trading for charisma)
- **Progress Tracking**: Monitor skill development velocity and adjust time estimates

---

## Future Considerations

### PvE Mode Integration
**Status**: Explicitly out-of-scope for this hobby project  
**Reason**: PvE mode prestige mechanics not finalized by BSG  
**Strategy**: Monitor for future inclusion if/when mechanics stabilize

### Prestige Rewards
**Current**: Prestige provides cosmetic rewards + reset progression  
**Future**: BSG may add gameplay benefits to prestige levels  
**App Strategy**: Add reward tracking when implemented

### Extended Prestige Levels
**Possibility**: BSG may add Prestige 7+ in future patches  
**Preparation**: Requirements table structure supports extension  
**Update Process**: Monitor wiki + patch notes for announcements

### Skill Transfer Refinement  
**Expected**: BSG will clarify Prestige 5+ skill retention rules  
**Current**: Plan for manual skill re-entry  
**Future**: Implement partial retention when rules are specified