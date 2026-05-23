# Goals System

The Goals system manages long-term progression objectives, mapping requirements against player state to generate prioritized task lists.

## System Overview

Goals are **static, predefined progression paths** that analyze the gap between current player state and target completion. Each goal generates a priority-scored list of missing requirements.

## Goal Architecture

### Data Structure Requirements

Goals must contain identification, description, completion requirements, and current status tracking. Each goal comprises multiple requirements of different types (quests, hideout stations, skill levels, items, player level, currency).

Requirements need target definitions, current state tracking, priority weighting, and dependency relationships to other requirements.

### Requirement Types

#### Quest Requirements
- **Target**: Specific quest completion
- **Dependencies**: Prerequisite quests
- **Data Source**: TarkovTracker API + tarkov.dev GraphQL

#### Hideout Requirements  
- **Target**: Station level (e.g., Intelligence Center Level 2)
- **Dependencies**: Item requirements, prior station levels
- **Data Source**: TarkovTracker API + tarkov.dev hideout data

#### Skill Requirements
- **Target**: Skill level (e.g., Strength 20)
- **Current**: Manual user input (no API available)
- **Tracking**: App-managed, reset on wipe/prestige events

#### Item Requirements
- **Target**: Specific items and quantities
- **Context**: Quest turn-ins, hideout upgrades
- **Priority**: Calculated based on goal proximity

#### Level Requirements
- **Target**: PMC level thresholds
- **Current**: TarkovTracker API
- **Note**: Not auto-synced via TarkovMonitor

#### Currency Requirements
- **Target**: Rouble amounts for prestige
- **Current**: Manual tracking (no stash API)
- **Validation**: User-reported values

---

## Implemented Goals

### 🏆 Prestige Level (MVP Priority)

**Target**: Complete all requirements for Prestige 1-6

**Why First**: 
- Well-defined requirements table
- Represents complete EFT progression
- Balances all game systems (quests, hideout, skills, currency)

**Data Sources**:
- Requirements: [Prestige System](Prestige-System) wiki page
- Progress: TarkovTracker API
- Skills: Manual user input

### 📦 Kappa Container (Planned)

**Target**: Complete all trader quest lines + all Collector items

**Complexity**: High
- Requires complete quest dependency mapping
- Multiple branching paths (BEAR/USEC specific quests)
- Collector item availability varies by wipe

**Data Sources**:
- Quest tree: tarkov.dev GraphQL
- Progress: TarkovTracker API  
- Collector items: Community-maintained lists

### 📚 Story Endings (Planned)

**Target**: Complete chosen story path (BEAR or USEC specific)

**Features**:
- Player-selectable story preference
- Mutually exclusive quest paths
- Ending-specific achievement unlocks

### 🔓 Lightkeeper Unlock (Planned)

**Target**: Complete complex Lightkeeper quest chain

**Complexity**: Very High
- Intricate prerequisite system
- Multi-stage quest dependencies
- High-value items with specific requirements

---

## Goal Processing Engine

### Gap Analysis Process
The system must continuously analyze the difference between current player state and goal completion requirements. This involves:

1. **Current State Acquisition**: Gathering player progress from APIs and manual inputs
2. **Requirement Mapping**: Loading static goal definitions with all prerequisites  
3. **Gap Identification**: Determining missing requirements per active goal
4. **Priority Scoring**: Weighting requirements by completion proximity and dependencies

### Priority Calculation Approach
Priority scoring combines multiple factors to determine task urgency:

- **Base Weight**: Inherent importance of requirement type (quest vs. item vs. skill)
- **Proximity Multiplier**: How close the requirement is to completion
- **Dependency Bonus**: Whether completing this requirement unlocks other requirements
- **Goal-Specific Weighting**: Adjustments based on the active goal type

### Critical Path Analysis
The system must identify blocking dependencies that gate progression:

- **Blocking Requirements**: Tasks that prevent completion of multiple other requirements
- **Dependency Chains**: Sequences of prerequisites that must be completed in order
- **Bottleneck Detection**: Requirements that create significant progression delays

---

## Goal State Management

### Goal Selection
- **Single Active Goal**: Only one goal can be active at a time
- **Goal Switching**: Allowed, but recalculates all priorities
- **Goal Progress**: Tracked independently, persisted locally

### Wipe Integration
- **Full Reset**: All goals reset to initial state
- **State Detection**: Compare TarkovTracker quest completion count
- **User Flow**: Confirm wipe event → reset goal progress → re-enter manual data

### Prestige Integration  
- **Partial Reset**: Quest/level requirements reset, prestige history preserved
- **Manual Trigger**: User confirms prestige event in app
- **State Update**: Fetch fresh TarkovTracker data → update gap calculation

---

## Future Goal Extensions

### Custom Goals
- **User-Defined**: Player creates own progression targets
- **Template System**: Pre-built goal templates with customization
- **Sharing**: Export/import custom goal definitions

### Goal Combinations
- **Multi-Goal Mode**: Track progress toward multiple goals
- **Priority Weighting**: Percentage allocation between goals
- **Conflict Resolution**: Handle overlapping requirements efficiently

### Community Goals  
- **Seasonal Events**: Time-limited progression objectives
- **Achievement Hunting**: Rare completion targets
- **Leaderboards**: Compare progress with friends