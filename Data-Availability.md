# Data Availability Matrix

Complete overview of all data sources, availability status, and integration strategies for Tarkov-Tactics.

## Summary Status

| Category | Available | Partial | Missing |
|----------|-----------|---------|---------|
| **Player Progress** | 4 | 1 | 2 |
| **Game Data** | 6 | 2 | 0 |
| **Recommendations** | 0 | 0 | 2 |
| **Community Data** | 0 | 2 | 1 |

---

## Player Progress Data

### ✅ Available via API

| Data Type | Source | Method | Auto-Sync | Notes |
|-----------|--------|--------|-----------|--------|
| Quest status (completed/failed) | TarkovTracker.org | Token auth | ✅ TarkovMonitor | Objective-level granularity |
| Hideout status | TarkovTracker.org | Token auth | ❌ Manual | Station + level tracking |
| Prestige status | TarkovTracker.org | Token auth | ✅ Auto-tracked | Since v1.20 (March 2026) |
| Player level | TarkovTracker.org | Token auth | ❌ Manual | Not logged by game client |

### ⚠️ Partial Availability

| Data Type | Source | Method | Limitation | Workaround |
|-----------|--------|--------|------------|------------|
| Stash inventory | Blitz.gg | Electron extraction | Research needed | Local file/IPC extraction |

### ❌ Missing Data

| Data Type | Reason | Impact | Alternative |
|-----------|--------|--------|-------------|
| Skill levels (Str/End/Cha) | Not in game logs | High - prestige requirements | Manual input + persistence |
| Survival rate / K/D | Not logged anywhere | Medium - risk assessment | Achievement-based proxy |

---

## Game Data (Static)

### ✅ Available via tarkov.dev GraphQL

| Data Type | Coverage | Update Frequency | Use Case |
|-----------|----------|------------------|----------|
| Quest data (items, maps, prereqs) | Complete | Daily | Dependency mapping, requirements |
| Hideout requirements | Complete | Weekly | Gap calculation, upgrade planning |
| Item prices (flea market) | Complete | 5-minute updates | Loot value scoring |
| Map data, container positions | Complete | Weekly | POI generation, route planning |
| Boss spawn chances + locations | Complete | Weekly | Risk assessment, Boss Rush |
| Locked room keys | Complete | Weekly | Access requirements, POI filtering |

### ⚠️ Partial Coverage

| Data Type | Available | Missing | Impact |
|-----------|-----------|---------|--------|
| Container loot chances | Container types + positions | Item spawn probabilities | Use community loot tables |
| Map loot density | Loose item positions | Container contents | Use as density metric only |

---

## Recommendation Engines

### ❌ Build Required (No API)

| Engine Type | Complexity | Reference Implementation | Status |
|-------------|------------|-------------------------|--------|
| Task priority scoring | Medium | RatScanner PR #746 | Portable algorithm |
| Item priority scoring | Medium | TarkovTracker source | Re-implement from GPL code |

**RatScanner Algorithm** (MIT Licensed):
- Task Priority: 30-50 points for immediate needs, 5-20 for future requirements
- Hideout Priority: 10-25 points based on station importance  
- Kappa Bonus: Additional 10 points for Collector quest items
- Market Value Bonus: Variable scoring based on flea market prices

**TarkovTracker Algorithm** (GPL-3.0 Source):
- Critical path calculation for blocking dependencies
- Confidence rating with pace dampening
- Available in public source, legally re-implementable

---

## Community & External Data

### ⚠️ Partial Sources

| Data Type | Source | Coverage | Maintenance | Reliability |
|-----------|--------|----------|-------------|-------------|
| Weapon optimization | tarkov-weapon-optimizer | Complete for meta builds | Active (MIT) | High |
| Container loot tables | Community curation | Major containers only | Manual updates | Medium |

### ❌ Needs Creation

| Data Type | Complexity | Alternative | Priority |
|-----------|------------|-------------|----------|
| Community loadout templates | Medium | Manual curation | Post-MVP |

**Weapon Optimizer Integration**:
- **Repo**: github.com/AhaiMk01/tarkov-weapon-optimizer (v2.3.0)
- **Tech**: React + TypeScript + HiGHS solver (WebAssembly)
- **Strategy**: Fork and add URL parameters for deep linking

---

## Integration Architecture

### Data Flow Priority
```
1. TarkovTracker API → Player state
2. tarkov.dev GraphQL → Static game data  
3. Local processing → Priority scores + POI data
4. Community sources → Loadout templates (optional)
```

### Sync Strategy

| Data Source | Frequency | Trigger | Fallback |
|-------------|-----------|---------|----------|
| TarkovTracker | App startup + manual | User request | Cached state |
| tarkov.dev | Daily | Automatic | Cached static data |
| Priority scores | Per-wipe | Goal change | Cached calculations |
| Community data | Weekly | Manual update | Embedded defaults |

### Cache Hierarchy
```
Level 1: Static game data (tarkov.dev) — 24h TTL
Level 2: Player progress (TarkovTracker) — Manual refresh  
Level 3: Computed scores (local) — Goal-dependent refresh
Level 4: Community templates — Weekly refresh
```

---

## Critical Dependencies

### External API Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| TarkovTracker downtime | Low | High | Cached progress data |
| tarkov.dev rate limits | Medium | Medium | Exponential backoff |
| TarkovMonitor breaks | Low | Medium | Manual quest entry |
| BSG API changes | Medium | Variable | Monitor upstream repos |

### Data Quality Risks

| Risk | Source | Impact | Detection |
|------|--------|--------|----------|
| Stale quest data | tarkov.dev lag | Wrong requirements | Version checks |
| Manual entry errors | User input | Wrong calculations | Validation rules |
| Prestige changes | BSG rebalancing | Wrong targets | Wiki monitoring |
| Price manipulation | Flea market | Wrong priorities | Price validation |

---

## Future Data Opportunities

### Blitz.gg Integration (High Value)
**Target**: Electron app data extraction
**Benefit**: Closes major data gaps (keys, attachments, exact inventory)
**Research**: Analyze IPC messages, local storage, SQLite databases
**Privacy**: All data remains local

**Expected Data**:
- Stash inventory with exact counts
- Key ownership for POI access calculation  
- Weapon attachments for loadout optimization
- Player statistics (survival rate proxy)
- Trader loyalty levels

### BSG Official APIs (Future)
**Possibility**: Official progression API from Battlestate Games
**Timeline**: No public roadmap
**Strategy**: Monitor for announcements, plan adaptation layer

### Community Integrations
- **Tarkov Market**: Real-time pricing alternatives
- **Wiki Parsing**: Automated prestige requirement updates  
- **Reddit Analysis**: Meta loadout template extraction

---

## Data Quality Assurance

### Input Validation Requirements
**Quest Progress Validation**: Ensure quest data contains required fields (ID, completion status) and maintains data type consistency
**Item Price Validation**: Verify price data has valid item IDs and non-negative pricing values  
**Player Level Validation**: Confirm level data falls within valid game ranges (1-79)
**Schema Compliance**: All data sources must conform to expected structure and field types

### Data Freshness Monitoring
**Staleness Detection**: Track time since last successful sync for each data source
**Threshold Management**: Different staleness thresholds per data source type  
**User Notification**: Alert users when data becomes unreliable due to age
**Automatic Refresh**: Trigger refresh when staleness exceeds acceptable limits

### Error Recovery Strategies
**TarkovTracker Timeout**: Fall back to cached progress data with staleness warnings
**Rate Limit Handling**: Implement exponential backoff for API rate limit recovery  
**Invalid Response**: Use default values or cached data when responses are malformed
**Cache Corruption**: Reinitialize cache and trigger fresh data synchronization