# Technical Architecture

High-level system design and data flow for the Tarkov-Tactics application.

## System Overview

Tarkov-Tactics operates as a **client-side application** with **external API dependencies** and **local data processing**. The architecture prioritizes offline capability, data privacy, and extensible goal systems.

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  TarkovTracker  │    │   tarkov.dev     │    │   Community     │
│    (Progress)   │    │  (Game Data)     │    │     Data        │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌────────────────────────────────────────────────────────────────────┐
│                     Tarkov-Tactics Client                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │  Data Sync   │  │Cache Manager │  │     Processing Layer     │  │
│  │   Layer      │  │              │  │                          │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
│                                                                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │Goal Engine   │  │Vibe Router   │  │     POI Score Engine     │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
│                                                                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │Item Priority │  │Loadout Gen   │  │   Next Raid Dashboard    │  │
│  │   Engine     │  │              │  │                          │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow Architecture

### Three-Layer Data Model

#### Layer 1: Live Data (Real-time)
**Source**: TarkovTracker.org API  
**Frequency**: App startup + manual refresh  
**Content**: Player-specific progress data
- Quest completion status with objective-level granularity
- Hideout station levels and construction status
- Prestige progression history and current level
- PMC level and experience points

#### Layer 2: Cached Game Data (Daily refresh)
**Source**: tarkov.dev GraphQL API  
**Frequency**: Daily automatic refresh  
**Content**: Static game information
- Complete item database with metadata and pricing
- Quest definitions with requirements and dependencies
- Map data including POI locations and boss spawns
- Hideout upgrade requirements and material costs

#### Layer 3: Computed Scores (Goal-dependent)
**Source**: Local processing engines  
**Frequency**: When goal changes or game data updates  
**Content**: Derived recommendation data
- Item priority scores weighted by active goal
- POI clusters with location scores per map
- Loadout templates optimized for each vibe

---

## Core Components

### 🔄 Data Sync Layer

**Purpose**: Manage API communications and data freshness

**Responsibilities**:
- **Player Data Sync**: Fetch progress from TarkovTracker API with rate limit handling
- **Game Data Refresh**: Daily updates from tarkov.dev GraphQL API
- **Change Detection**: Identify wipe events and prestige changes
- **Error Recovery**: Graceful degradation when APIs are unavailable
- **Cache Invalidation**: Determine when cached data needs refreshing

**Constraints**:
- Must respect API rate limits (TarkovTracker: headers provided, tarkov.dev: ~60 req/min)
- Should minimize network requests through intelligent caching
- Must handle API downtime without breaking app functionality
- Should detect and adapt to API schema changes

### 💾 Cache Manager

**Purpose**: Offline capability and performance optimization

**Responsibilities**:
- **Multi-Layer Caching**: Different TTL policies for different data types
- **Storage Management**: Efficient use of local storage space
- **Compression**: Reduce storage footprint for large datasets
- **Validation**: Ensure cached data integrity and freshness
- **Cleanup**: Remove stale or corrupted cache entries

**Storage Strategy**:
- **Player Data**: Manual refresh only (no TTL)
- **Game Data**: 24-hour TTL with size limits
- **Computed Data**: Goal-dependent refresh triggers
- **Platform Adaptation**: localStorage (web), file system (desktop)

### 🎯 Goal Engine

**Purpose**: Calculate progression gaps and requirement priorities

**Core Functions**:
- **Gap Analysis**: Compare current player state against goal requirements
- **Priority Calculation**: Weight requirements by completion proximity and dependencies
- **Critical Path Detection**: Identify blocking requirements that gate progress
- **Progress Tracking**: Monitor goal completion over time

**Processing Requirements**:
- Must handle multiple goal types (prestige, kappa, story endings, lightkeeper)
- Should identify interdependent requirements across different goal systems
- Must adapt to player state changes (wipe events, prestige resets)
- Should provide clear reasoning for priority assignments

### 🧭 Vibe Router

**Purpose**: Transform goal gaps + vibe selection into actionable recommendations

**Strategy Patterns**:
- **Loot Run Strategy**: Optimize for safety, rouble efficiency, low risk tolerance
- **PvP Strategy**: Maximize quest progress regardless of risk factors
- **Boss Rush Strategy**: Target specific bosses with optimized routes and loadouts

**Decision Factors**:
- **Map Selection**: Different criteria per vibe (safety vs. quest density vs. boss spawns)
- **POI Prioritization**: Risk-reward calculations adapted to player intent
- **Resource Allocation**: Budget distribution between weapon, armor, and supplies
- **Time Estimation**: Expected raid duration and success probability

### 🏆 Item Priority Engine

**Purpose**: Calculate item importance scores per goal

**Scoring Components**:
- **Task Requirements**: Immediate vs. future quest needs with proximity weighting
- **Hideout Usage**: Station upgrade requirements and construction dependencies
- **Goal Bonuses**: Specific multipliers for prestige/kappa/story requirements
- **Market Value**: Rouble-per-slot efficiency for loot optimization
- **Rarity Factor**: Availability and acquisition difficulty

**Adaptation Constraints**:
- Must recompute when goals change or player state updates
- Should handle wipe events with complete recalculation
- Must account for player trader access and skill levels
- Should provide clear reasoning for high-priority items

### 📍 POI Score Engine

**Purpose**: Rate Points of Interest based on goal relevance and vibe preferences

**Scoring Methodology**:
- **Loot Density Analysis**: Container clustering with expected value calculation
- **Access Requirements**: Key ownership impact on POI viability
- **Risk Assessment**: Boss spawns, PMC traffic, and extract distance
- **Goal Relevance**: Priority item availability at specific locations

**Clustering Constraints**:
- Must handle varying map sizes and container densities
- Should account for key requirements and player ownership
- Must balance loot potential against access difficulty
- Should provide 3-5 top POIs per map for recommendation clarity

### ⚙️ Loadout Generator

**Purpose**: Generate optimized gear recommendations based on vibe and budget

**Optimization Factors**:
- **Budget Constraints**: Vibe-dependent allocation between weapon, armor, and gear
- **Trader Limitations**: Available items based on current loyalty levels
- **Vibe Requirements**: Different optimization targets per raid intent
- **Player Preferences**: Adaptation based on survival rate and skill level

**Integration Points**:
- **Weapon Optimization**: Integration with existing optimization algorithms
- **Armor Selection**: Protection vs. mobility trade-offs based on vibe
- **Utility Items**: Medical supplies and equipment optimized for raid type
- **Cost Efficiency**: Budget allocation optimization within constraints

---

## State Management

### Wipe & Prestige Event Handling

**Event Detection**:
- **Wipe Events**: Significant reduction in quest completion percentage
- **Prestige Events**: Increase in prestige level with quest reset
- **API Comparison**: Automated detection through progress delta analysis
- **User Confirmation**: Manual triggers for ambiguous state changes

**State Reset Procedures**:
- **Wipe Response**: Complete goal progress reset and cache invalidation
- **Prestige Response**: Partial reset with skill retention rules
- **User Onboarding**: Re-entry flows for manual data (skills, preferences)
- **Data Migration**: Preserve relevant historical progress

### Data Persistence Strategy

**Local Storage Approach**:
- **Privacy Priority**: All data remains on user's device
- **Platform Adaptation**: Different storage mechanisms per deployment type
- **Backup Capability**: Export/import functionality for user data
- **Cleanup Procedures**: Automatic removal of outdated computed scores

**Persistence Layers**:
- **Player State**: Progress data from APIs plus manual inputs
- **Computed Results**: Goal-specific calculations with timestamps
- **User Preferences**: Settings and customizations
- **Cache Data**: Temporary storage with TTL management

---

## Deployment Architecture

### Platform Considerations

#### Web Application Deployment
**Advantages**: Simple deployment, instant updates, no installation required
**Limitations**: No file system access, limited offline capability
**Use Case**: MVP development and rapid iteration

#### Desktop Application (Electron)
**Advantages**: Full file system access, enhanced offline capability
**Limitations**: Platform-specific builds, update complexity
**Use Case**: Advanced integrations (Blitz.gg) and enhanced functionality

### Hybrid Development Strategy
- **Phase 1**: Web application for core functionality validation
- **Phase 2**: Desktop application for enhanced integrations
- **Shared Core**: Business logic modules reused across platforms

---

## Performance Considerations

### Loading Strategy
**Progressive Enhancement Pattern**:
1. **Immediate**: Show cached interface and data
2. **Fast**: Sync player data from TarkovTracker
3. **Background**: Update game data if stale
4. **Final**: Generate fresh recommendations

### Resource Optimization
- **Lazy Loading**: Compute scores only for active goals
- **Data Compression**: Reduce cache storage requirements  
- **Memory Management**: Clean up unused computed data
- **Network Efficiency**: Batch requests and minimize API calls

### Rate Limit Management
**Strategy Requirements**:
- Exponential backoff for API failures
- Request queuing for burst handling
- Cache-first approach to reduce API dependency
- User feedback for rate limit situations

---

## Integration Points

### External API Dependencies
**TarkovTracker.org Integration**:
- Player progress data with quest completion tracking
- Rate limit respect and error handling
- Token-based authentication management

**tarkov.dev Integration**:
- Static game data with daily refresh cycles
- GraphQL query optimization
- Rate limit management and caching

### Community Tool Integration
**Weapon Optimizer Integration**:
- Algorithm reuse for loadout generation
- Deep linking for external optimization tools
- WASM solver integration options

### Future Integration Possibilities
**Blitz.gg Data Extraction**:
- Local file system access for enhanced data
- Stash inventory and key ownership
- Desktop-only feature requiring Electron

## Architectural Constraints

### Performance Limits
- Must generate dashboard recommendations in under 30 seconds
- Should handle large datasets (thousands of items, quests, map POIs)
- Must remain responsive during background processing

### Data Constraints  
- No server-side processing or storage
- Privacy-first approach with local data handling
- Graceful degradation when APIs are unavailable

### Platform Constraints
- Web version limited to browser storage and API capabilities
- Desktop version requires cross-platform compatibility
- Mobile considerations for potential future expansion