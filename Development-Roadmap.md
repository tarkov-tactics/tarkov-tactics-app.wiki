# Development Roadmap

Project timeline, priorities, and research tasks for Tarkov-Tactics development.

## Project Status

**Current Phase**: Research & Planning  
**Target MVP**: Prestige goal with 3 Vibes (Loot Run, PvP/Mixed, Boss Rush)  
**Timeline**: Hobby project - no fixed deadlines  

## Critical Path (Pre-MVP)

### 🔍 API Verification & Integration
**Status**: Not started  
**Priority**: Highest - Blocks all other development

#### 1. TarkovTracker.org API Testing
- [ ] **Token Creation**: Test token generation via tarkovtracker.org/settings
- [ ] **Response Structure**: Document `GET /progress` response format
- [ ] **Objective Granularity**: Verify objective-level tracking works as expected
- [ ] **Prestige Object**: Document prestige status structure (added v1.20)
- [ ] **Rate Limiting**: Test rate limit headers and enforcement
- [ ] **Error Handling**: Document error codes and recovery patterns

**Research Questions**:
- Is objective completion tracked at sub-task level?
- How reliable is prestige history data?
- What happens during TarkovTracker downtime?

#### 2. tarkov.dev GraphQL Exploration  
- [ ] **Container Data**: Verify `lootContainers` + `lootLoose` response structure
- [ ] **Item Granularity**: Test if container→item mapping is sufficient for POI scoring
- [ ] **Boss Data**: Verify spawn location coordinates and escort details
- [ ] **Rate Limits**: Test 60 req/min enforcement and backoff strategies
- [ ] **Data Quality**: Validate item prices and map data accuracy

**Research Questions**:
- Are container positions accurate enough for route planning?
- How fresh are item prices during market volatility?
- Is boss spawn data reliable across wipes?

### 🏆 Prestige Requirements Update
**Status**: Partially complete  
**Priority**: High - Required for goal engine accuracy

#### Tasks
- [ ] **Wiki Verification**: Cross-reference current [wiki](https://escapefromtarkov.fandom.com/wiki/Prestige) against app data
- [ ] **Skill Transfer Mechanics**: Document P5+P6 skill retention rules when BSG finalizes them
- [ ] **Quest Dependency Mapping**: Build complete prerequisite chains for prestige quests
- [ ] **Update Automation**: Design mechanism for detecting BSG balance changes

**Current Gaps**:
- Skill transfer mechanics for Prestige 5+6 not finalized by BSG
- Quest dependency chains need validation against current game state
- No automated detection of requirement changes

### 🔬 Algorithm Implementation
**Status**: Not started  
**Priority**: High - Core app functionality

#### 3. TarkovTracker Recommendation Algorithm
- [ ] **Source Analysis**: Study tarkovtracker-org/TarkovTracker GPL-3.0 source
- [ ] **Critical Path Logic**: Document composables/stores for task prioritization  
- [ ] **Adaptation Strategy**: Port Kappa algorithm to Prestige goal format
- [ ] **Testing**: Validate against known progression scenarios

**Reference**: TarkovTracker v1.23.0+ recommendation system in dashboard

#### 4. RatScanner Priority Algorithm Port
- [ ] **Algorithm Review**: Study [RatScanner PR #746](https://github.com/RatScanner/RatScanner/pull/746)
- [ ] **Implementation**: Port priority calculation (task: 30-50pts, hideout: 10-25pts)
- [ ] **Extension**: Add goal-specific weighting for prestige requirements
- [ ] **Validation**: Test against community expectations

**License**: MIT - can be directly ported

### 🔧 Tool Integration
**Status**: Not started  
**Priority**: Medium - Enhances user experience

#### 5. tarkov-weapon-optimizer Fork
- [ ] **Repo Fork**: Fork [AhaiMk01/tarkov-weapon-optimizer](https://github.com/AhaiMk01/tarkov-weapon-optimizer) v2.3.0
- [ ] **URL Parameters**: Implement deep linking (`?weapon=ak74&budget=50000&traderLevel=3`)
- [ ] **Integration**: Embed WASM solver or use hosted version
- [ ] **Testing**: Validate optimization results across trader levels

**Current Status**: No URL parameter support exists - requires fork

#### 6. State Change Detection
- [ ] **Wipe Detection**: Quest completion delta logic (>50% reset = wipe)
- [ ] **Prestige Detection**: Compare prestige levels between syncs
- [ ] **User Flows**: Design manual confirmation dialogs
- [ ] **Recovery**: Handle false positives and edge cases

**Edge Cases**:
- TarkovTracker API downtime during actual wipe
- Partial quest resets (event-based)
- User manually resetting quest progress

---

## High-Value Research Stream

### 🎯 Blitz.gg Electron Extraction  
**Status**: Not started  
**Priority**: High value, separate development track  
**Impact**: Would close largest data gaps (skills, keys, stash items)

#### Research Tasks
- [ ] **App Analysis**: Download and analyze Blitz.gg Electron app structure
- [ ] **DevTools Inspection**: Open DevTools, trace IPC messages between main/renderer
- [ ] **Data Path Discovery**: Identify local data storage (SQLite, JSON, user files)
- [ ] **Privacy Analysis**: Ensure data extraction keeps information local

#### Expected Data Points
- **Stash Inventory**: Complete item list with quantities
- **Key Ownership**: For POI access calculation  
- **Weapon Attachments**: For loadout optimization with owned parts
- **Player Statistics**: Survival rate, K/D (as skill proxy)
- **Trader Loyalty**: Exact loyalty levels vs. quest-derived estimates

#### Implementation Options
1. **Local File Read**: If data stored in accessible files
2. **IPC Hooking**: If data available via inter-process communication  
3. **Named Pipes**: If app exposes data through system interfaces
4. **Memory Reading**: Only as last resort due to complexity

#### Success Metrics
- [ ] Can reliably extract stash inventory
- [ ] Can determine key ownership status  
- [ ] Can identify available weapon attachments
- [ ] Privacy: All data remains on user's machine
- [ ] Reliability: Works across Blitz.gg updates

---

## Mid-Term Features (Post-MVP)

### 📚 Additional Goals Implementation
**Priority**: Medium - Expands app utility

#### Goal Expansion Roadmap
1. **Kappa Container Goal**
   - Complete trader quest line mapping
   - Collector item tracking integration
   - BEAR/USEC path differentiation

2. **Story Endings Goal**  
   - Branching quest path support
   - Player faction preference handling
   - Ending-specific achievement tracking

3. **Lightkeeper Unlock Goal**
   - Complex dependency chain modeling
   - Multi-stage quest requirement tracking
   - High-value item prioritization

#### Implementation Strategy
- Reuse existing goal engine architecture
- Add goal-specific priority modifiers  
- Create goal selection UI for switching between targets

### 🎨 Community Content Integration
**Priority**: Low - Nice-to-have enhancements

#### 10. Community Loadout Templates
- [ ] **Template Curation**: Curated JSON with meta loadouts per vibe + trader level
- [ ] **Source Analysis**: Reddit meta analysis, streamer preferences  
- [ ] **Template Engine**: System for loading and customizing loadout templates
- [ ] **User Contributions**: Framework for community template sharing

#### 11. Advanced Analytics
- [ ] **Achievement Proxy**: Use tarkov.dev `playersCompletedPercent` for skill estimation
- [ ] **Skill Slider**: Manual skill assessment (Beginner/Intermediate/Veteran)
- [ ] **Risk Multiplier**: Adjust recommendations based on estimated player skill
- [ ] **Success Tracking**: Monitor recommendation effectiveness per user

#### 12. Enhanced Integrations  
- [ ] **Goon Tracking**: Integrate tarkov.dev `GoonReport` for real-time goon positions
- [ ] **Live Events**: Detect special events and adapt recommendations
- [ ] **Wipe Timing**: Adjust priorities based on wipe stage (early/mid/late)

---

## Open Architecture Decisions

### Platform Choice
**Decision Required**: Web app vs. Electron desktop app

| Factor | Web App | Electron App |
|--------|---------|--------------|
| **Development Speed** | ✅ Faster | ❌ Slower |
| **Deployment** | ✅ Simple | ❌ Platform builds |
| **File Access** | ❌ Limited | ✅ Full access |
| **Blitz.gg Integration** | ❌ Not possible | ✅ Possible |
| **Updates** | ✅ Instant | ❌ Download required |
| **Offline Capability** | ⚠️ Limited | ✅ Full |

**Recommendation**: Start with web app for MVP, migrate to Electron for v2

### Data Persistence Strategy  
**Decision Required**: Local storage vs. backend database

#### Local Storage (Recommended)
**Pros**: Privacy, no server costs, offline capability  
**Cons**: No sync between devices, limited backup options
**Technology**: localStorage (web), Electron Store (desktop)

#### Backend Database
**Pros**: Device sync, cloud backup, analytics  
**Cons**: Privacy concerns, server costs, complexity
**Technology**: Supabase, Firebase, custom backend

**Recommendation**: Local storage for hobby project scope

### Prestige Update Mechanism
**Decision Required**: Static JSON vs. dynamic scraping

#### Static JSON in Repo (Recommended)  
**Pros**: Reliable, version controlled, no runtime dependencies  
**Cons**: Manual updates required, potential lag behind changes  
**Process**: Monitor wiki, update JSON, deploy new version

#### Dynamic Wiki Scraping
**Pros**: Always up-to-date, automatic updates  
**Cons**: Brittle, dependent on wiki structure, potential legal issues  
**Complexity**: HTML parsing, change detection, fallback handling

**Recommendation**: Static JSON with manual update process

---

## Risk Mitigation

### External Dependency Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **TarkovTracker API Changes** | Medium | High | Cache player data, monitor changelog |
| **tarkov.dev Rate Limits** | High | Medium | Exponential backoff, daily cache refresh |
| **BSG Prestige Rebalancing** | High | High | Wiki monitoring, quick update process |
| **TarkovMonitor Deprecation** | Low | Medium | Manual quest entry fallback |

### Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Cache Corruption** | Medium | Medium | Validation, automatic recovery |
| **Performance Issues** | Medium | Low | Progressive loading, optimization |
| **Browser Compatibility** | Low | Low | Modern browser requirement |
| **User Data Loss** | Low | High | Export/import functionality |

### Scope Creep Risks

| Risk | Mitigation |
|------|------------|
| **Feature Expansion** | Strict MVP focus, post-MVP roadmap |
| **Perfect Data Coverage** | Accept API limitations, document gaps |
| **Performance Optimization** | Ship working MVP, optimize later |
| **Cross-Platform Support** | Start web-only, add platforms later |

---

## Success Metrics

### MVP Success Criteria
- [ ] **Functional TarkovTracker Integration**: Reliable quest/hideout sync  
- [ ] **Accurate Prestige Gap Analysis**: Correct missing requirement identification
- [ ] **Working Vibe System**: All three vibes generate different recommendations
- [ ] **POI Scoring**: Recommendations feel accurate to experienced players
- [ ] **Loadout Generation**: Produces reasonable gear suggestions

### User Experience Goals  
- [ ] **30-Second Dashboard**: From app open to raid recommendation in <30 seconds
- [ ] **Offline Capability**: Works without internet after initial setup
- [ ] **No Manual Data Entry**: Minimize user input beyond initial setup  
- [ ] **Clear Reasoning**: User understands why recommendations were made

### Technical Goals
- [ ] **Reliable APIs**: <5% sync failure rate under normal conditions
- [ ] **Performance**: Dashboard generation in <2 seconds
- [ ] **Data Accuracy**: >95% accuracy vs. manual verification  
- [ ] **Maintainability**: Code structured for easy goal addition

---

## Next Steps

### Immediate Actions (This Week)
1. **API Token Testing**: Create TarkovTracker account, generate token, test endpoints
2. **GraphQL Exploration**: Run test queries against tarkov.dev, document response formats
3. **Prestige Verification**: Cross-reference wiki requirements, update any discrepancies

### Short Term (Next Month)  
1. **Algorithm Implementation**: Port RatScanner priority system
2. **Basic Goal Engine**: Implement prestige gap analysis
3. **Simple UI**: Create basic dashboard for testing recommendations

### Medium Term (Next Quarter)
1. **Full Vibe System**: Implement all three vibe strategies  
2. **POI Engine**: Complete map scoring and recommendation system
3. **MVP Testing**: Internal testing with real player data

This roadmap prioritizes **validation over implementation** - ensuring the core concept works before building complex features.