# Open Source Tools

Existing open-source tools that Tarkov-Tactics can leverage, fork, or integrate with for enhanced functionality.

## Integration Strategy

Rather than rebuilding existing functionality, Tarkov-Tactics identifies and integrates proven open-source tools where possible. This accelerates development and leverages community-maintained solutions.

---

## Primary Integration Targets

### 🔧 tarkov-weapon-optimizer
**Repository**: [github.com/AhaiMk01/tarkov-weapon-optimizer](https://github.com/AhaiMk01/tarkov-weapon-optimizer)  
**License**: MIT  
**Status**: Actively maintained, latest release v2.3.0  
**Stars**: ~57 stars, regular commits

#### Technology Stack
- **Frontend**: React + TypeScript + Vite
- **Solver**: HiGHS Linear Programming Solver via WebAssembly
- **Data Source**: tarkov.dev GraphQL API  
- **Architecture**: Fully client-side optimization

#### Current Capabilities  
- Optimizes weapons by recoil, ergonomics, and price
- Configurable constraints (budget, min ergonomics, max recoil)
- Real-time calculation using linear programming
- No server dependencies - runs entirely in browser

#### Integration Plan
**Option 1: Fork + URL Parameters** (Recommended)
- Extend existing tool with deep linking support for automation
- URL parameters for weapon type, budget, trader level, and constraint preferences
- Maintains existing optimization algorithms while adding integration capabilities
- Hosted separately with API-like URL interface for Tarkov-Tactics

**Option 2: Embed WASM Solver**
- Import HiGHS optimization solver directly into Tarkov-Tactics
- Reimplement weapon optimization logic with full customization
- Complete control over user experience and constraint handling
- No external dependencies or URL parameter complexity

**Trade-offs**:
- **Fork**: Faster implementation, maintains proven optimizations, external hosting required
- **Embed**: Full customization, integrated UX, requires algorithm re-implementation

#### Required Extensions
- [ ] **URL Parameter Support**: Deep linking for automated optimization
- [ ] **Trader Level Integration**: Filter weapons by available trader levels
- [ ] **Vibe Constraints**: Different optimization priorities per vibe
- [ ] **Stash Integration**: Prioritize owned attachments (future Blitz.gg integration)

---

### 🎯 RatScanner Priority Algorithm  
**Repository**: [RatScanner/RatScanner#746](https://github.com/RatScanner/RatScanner/pull/746)  
**License**: MIT  
**Status**: Open PR (December 2025), algorithm documented  
**Purpose**: Item priority calculation for quest/hideout optimization

#### Algorithm Overview
**Priority Scoring System** (MIT Licensed from RatScanner):
- **Task Priority**: 30-50 points for immediate quest needs, 5-20 points for future requirements
- **Hideout Priority**: 10-25 points based on hideout station importance and upgrade sequence
- **Special Bonuses**: Additional 10 points for Kappa Container (Collector quest) items
- **Market Value**: Variable bonus based on rouble value per inventory slot efficiency
- **Composite Score**: Combined weighted scoring for comprehensive item prioritization

#### Adaptation for Tarkov-Tactics
**Goal-Specific Extensions**:
- **Prestige Goals**: Additional 25 points for prestige-required items
- **Kappa Goals**: Extra 15 points for Collector quest items  
- **Lightkeeper Goals**: Bonus 20 points for Lightkeeper chain requirements
- **Vibe Adjustments**: Loot Run vibe adds rouble-per-slot value weighting
- **Player Context**: Adapt scoring based on current progression and available traders

#### Implementation Status
- **Algorithm**: Well-documented, ready for porting
- **License**: MIT - full reuse permitted
- **Integration**: Direct port with goal-specific extensions
- **Testing**: Validate against community expectations

---

## Supporting Ecosystem

### 🗂️ tarkovtracker-org Ecosystem
**Primary Repository**: [tarkovtracker-org/TarkovTracker](https://github.com/tarkovtracker-org/TarkovTracker)  
**License**: GPL-3.0  
**Status**: Active development, 90+ releases

#### Available Components

##### TarkovTracker Main App (GPL-3.0)
- **Recommendation Algorithm**: Readable source code for critical path calculation
- **Data Models**: Quest/hideout/prestige data structures  
- **UI Patterns**: Established UX patterns for progress tracking
- **Strategy**: Algorithm re-implementation (GPL-3.0 compatible)

##### tarkovdata (Community Data)
- **Repository**: Community-maintained JSON data files
- **Content**: Quest definitions, hideout requirements, item relationships
- **Use Case**: Fallback data source or validation against tarkov.dev
- **License**: Community contribution, check individual files

##### tarkov-data-overlay (MIT)  
- **Repository**: TypeScript overlay framework
- **Built On**: tarkov.dev GraphQL API
- **Use Case**: Data transformation patterns and GraphQL query optimization
- **Integration**: Reference implementation for data handling

#### Integration Approach
**Critical Path Algorithm Re-implementation** (GPL-3.0 compliant):
- **Source Analysis**: Study TarkovTracker source code for algorithm understanding
- **Clean Room Implementation**: Build equivalent functionality without code copying
- **Functionality**: Identify blocking quest dependencies and calculate critical progression paths
- **Output**: Prioritized task lists with blocking counts and reasoning explanations
- **Legal Compliance**: Algorithm concepts reusable, specific code requires re-implementation

---

## Future Integration Candidates

### 📊 Community Analytics Tools

#### tarkov-market Trackers
- **Purpose**: Alternative pricing data sources
- **Status**: Various repositories, mixed maintenance  
- **Benefit**: Price validation, market trend analysis
- **Priority**: Low - tarkov.dev provides sufficient pricing

#### EFT Wiki Scrapers
- **Purpose**: Automated prestige requirement updates
- **Status**: Various implementations  
- **Benefit**: Automatic detection of BSG requirement changes
- **Risk**: Fragile, dependent on wiki structure changes

### 🔍 Map Data Enhancement

#### Map Analysis Tools
- **tarkov-map-parser**: Extracts map data from game files
- **eft-zone-analyzer**: Heat map generation for PMC activity
- **Status**: Community projects, varying quality
- **Integration**: POI risk scoring enhancement

#### Route Optimization
- **pathfinding-libraries**: A* and Dijkstra implementations  
- **Use Case**: Optimal POI routing within maps
- **Priority**: Medium - enhances recommendation quality

---

## Integration Architecture

### Tool Selection Criteria

#### Primary Criteria
1. **Active Maintenance**: Regular commits, responsive maintainers
2. **Permissive License**: MIT, Apache, or GPL-compatible  
3. **Quality Code**: Good documentation, test coverage
4. **Tarkov-Specific**: Built for EFT, understands game mechanics

#### Secondary Criteria  
1. **Community Adoption**: Used by other EFT tools
2. **Performance**: Suitable for client-side use
3. **Extensibility**: Can be modified for Tarkov-Tactics needs
4. **Data Compatibility**: Uses tarkov.dev or compatible sources

### Integration Patterns

#### Fork Strategy (Preferred for Core Tools)
**Weapon Optimizer Fork Example**:
- **Base Functionality**: Maintain existing HiGHS optimization solver and core algorithms
- **Extension Layer**: Add Tarkov-Tactics specific constraints and vibe requirements
- **Integration Points**: Budget allocation, trader level filtering, stash item prioritization
- **Constraint Handling**: Combine base optimization with vibe-specific preferences and player limitations

#### Library Integration (For Algorithms)
**RatScanner Algorithm Integration Example**:
- **Base Algorithm**: Import and use existing priority calculation as foundation
- **Goal Extensions**: Add goal-specific bonuses and multipliers on top of base scoring
- **Vibe Modifiers**: Apply current vibe preferences to modify item priorities
- **Player Context**: Factor in player progression, trader access, and current objectives

#### API Integration (For External Services)
// Example: TarkovTracker API integration
class TarkovTrackerClient {
  async getPlayerProgress(token) {
    try {
      const response = await this.rateLimitedFetch('/api/progress', {
        headers: { Authorization: `Bearer ${token}` }
      })
      return this.normalizeProgressData(response)
    } catch (error) {
      return this.handleApiError(error)
    }
  }
}
```

### Code Organization  
```
src/
  integrations/
    weapon-optimizer/     # Forked weapon optimizer
      core/              # Base HiGHS solver
      extensions/        # Tarkov-Tactics specific features
    ratscanner/          # Ported priority algorithm  
    tarkov-tracker/      # API client + data models
    tarkov-dev/          # GraphQL client + cache
  engines/               # Core Tarkov-Tactics logic
    goal-engine/
    vibe-router/
    poi-scorer/
  ui/                    # Application interface
```

---

## Licensing Compliance

### License Compatibility Matrix

| Tool | License | Can Fork | Can Embed | Can Redistribute | Notes |
|------|---------|----------|-----------|------------------|--------|
| **weapon-optimizer** | MIT | ✅ | ✅ | ✅ | Full freedom |
| **RatScanner algorithm** | MIT | ✅ | ✅ | ✅ | Algorithm only, not full app |
| **TarkovTracker** | GPL-3.0 | ✅ | ❌ | ✅ | Must remain GPL, algorithm re-implementation OK |
| **tarkov-data-overlay** | MIT | ✅ | ✅ | ✅ | Pattern reference |

### Compliance Strategy  
- **MIT Tools**: Full integration freedom, attribution required
- **GPL Tools**: Algorithm study + clean room re-implementation
- **Community Data**: Individual file license checking required
- **Attribution**: Maintain clear attribution for all integrated tools

### Legal Safeguards
**Attribution Requirements**:
- **Source Documentation**: Clear attribution in code comments for adapted algorithms
- **License Compliance**: Maintain original license references and modification notes
- **Repository Links**: Include links to original implementations for transparency
- **Modification Tracking**: Document specific changes made for Tarkov-Tactics integration

**Example Attribution Format**:
- Algorithm source: RatScanner PR #746 (MIT License)
- Original repository and pull request links
- Specific modifications: goal-specific weighting additions
- Compliance status: MIT license allows modification and redistribution