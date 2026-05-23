# TarkovTracker API Integration

TarkovTracker.org serves as the primary data source for player progression tracking. This page documents the API capabilities, limitations, and integration strategy.

## API Overview

**Service**: TarkovTracker.org RESTful API  
**Authentication**: Bearer token authentication (user-generated)  
**Rate Limiting**: Response headers provided for rate limit management  
**Maintenance Status**: Active development with regular updates and releases

## Technology Stack

- **Framework**: Nuxt 4 + Supabase backend
- **License**: GPL-3.0 (source code publicly available)
- **Infrastructure**: Production-ready with rate limiting and monitoring
- **API Versioning**: Semantic versioning with stable endpoint contracts

---

## Data Capabilities

### ✅ Player Quest Progress
**Coverage**: Complete quest completion tracking with objective-level granularity  
**Sync Method**: Automatic synchronization via TarkovMonitor client application  
**Manual Override**: User-controlled manual quest completion marking  
**Data Quality**: Real-time updates for quest completions, objectives tracked individually

**Key Features**:
- Quest completion and failure status tracking
- Individual objective progress with counts and targets
- Dependency chain support for prerequisite quests
- Historical completion data preservation

### ✅ Hideout Construction Status  
**Coverage**: All hideout stations with current construction levels  
**Sync Method**: Manual user updates (not automatically detected)  
**Data Granularity**: Station-level tracking with completion status  

**Key Features**:
- Construction level tracking per station
- Completion status for ongoing upgrades  
- Station dependency relationship support
- Requirements tracking for next upgrade levels

### ✅ Prestige Progression (Available since v1.20)
**Coverage**: Complete prestige history and current status  
**Sync Method**: Automatic tracking of prestige events  
**Historical Data**: Full prestige progression record per wipe  

**Key Features**:
- Current prestige level tracking
- Historical prestige completion dates
- Wipe-specific prestige progress
- Reset event detection and handling

### ✅ Player Level Information
**Coverage**: PMC level and experience tracking  
**Sync Method**: Manual user input (not auto-synchronized)  
**Update Frequency**: User-dependent accuracy  

**Limitations**: Not automatically updated through TarkovMonitor integration

---

## Data Limitations

### ❌ Skill Level Tracking
**Missing Data**: All soft skills (Strength, Endurance, Charisma, etc.)  
**Root Cause**: Skill progression not logged in game client files  
**Impact**: Manual input required for skill-dependent calculations  
**Workaround**: Application-managed skill tracking with manual entry

### ❌ Player Statistics  
**Missing Data**: Survival rates, K/D ratios, raid statistics  
**Root Cause**: Performance data not available in game logs  
**Impact**: Limited ability to assess player skill for recommendations  
**Workaround**: Achievement-based proxies or manual assessment

### ❌ Inventory Management
**Missing Data**: Stash contents, item ownership, key possession  
**Root Cause**: No game memory access or inventory API  
**Impact**: Cannot optimize recommendations based on owned items  
**Alternative**: Potential integration with third-party tools (Blitz.gg)

### ❌ Recommendation Services
**Missing Data**: Task prioritization API endpoints  
**Available Alternative**: Frontend recommendation algorithms in public source  
**Strategy**: Algorithm re-implementation from GPL-3.0 source code  
**Legal Status**: Clean-room implementation permitted under GPL terms

---

## Integration Architecture

### Authentication Strategy
**Token Generation**: User-managed API tokens via TarkovTracker settings  
**Security Model**: Read-only access to user's own progression data  
**Storage Requirements**: Secure local storage for token persistence  
**Validation Process**: Token verification on each API interaction

### Rate Limit Management  
**Detection Method**: Response headers indicate current limits and reset times  
**Enforcement Level**: API-level rate limiting with clear feedback  
**Handling Strategy**: Exponential backoff with request queuing  
**User Experience**: Graceful degradation during rate limit periods

### Error Recovery Procedures
**Network Failures**: Cached data fallback with staleness indicators  
**API Downtime**: Offline mode with last-known state preservation  
**Authentication Issues**: User re-authentication flow with clear guidance  
**Data Corruption**: Validation and recovery mechanisms for inconsistent state

---

## TarkovMonitor Integration

**Purpose**: Automated quest completion synchronization  
**Technology**: C# Windows application for log file monitoring  
**Coverage**: Quest completions and objective updates only  
**Limitations**: Does not sync hideout upgrades, player level, or skill progression

### Supported Events
- Quest completion and failure detection
- Individual objective progress updates  
- Quest dependency resolution
- Real-time synchronization during active play

### Unsupported Events
- Hideout station construction or upgrades
- Player level changes or experience gains
- Skill level progression or training
- Inventory changes or item acquisition

---

## Data Sync Strategy

### Sync Frequency Requirements
**Player Progress**: Application startup and user-triggered refresh  
**Progress Validation**: Periodic consistency checks for data integrity  
**Change Detection**: Delta analysis for wipe and prestige event identification  
**Offline Capability**: Local caching for extended offline use

### State Change Detection
**Wipe Event Detection**: Significant reduction in quest completion percentage  
**Prestige Event Detection**: Prestige level increase with associated quest resets  
**Validation Mechanisms**: Multiple data points confirmation for state changes  
**User Confirmation**: Manual verification for ambiguous state transitions

### Cache Management Strategy  
**Storage Approach**: Local persistence with configurable retention periods  
**Invalidation Triggers**: Goal changes, detected state resets, manual refresh  
**Compression Options**: Efficient storage for large progression datasets  
**Backup Capabilities**: Export/import functionality for user data portability

---

## Integration Constraints

### API Dependencies
**Availability Requirements**: TarkovTracker service uptime and accessibility  
**Network Dependencies**: Internet connectivity for real-time synchronization  
**Version Compatibility**: API endpoint stability across service updates  
**Rate Limit Compliance**: Request volume management within service limits

### Data Quality Factors
**Timeliness**: Manual update dependency for hideout and level information  
**Completeness**: Missing skill and performance data requiring alternative sources  
**Accuracy**: User input reliability for manually tracked progression elements  
**Consistency**: Cross-validation requirements for conflicting data sources

### Technical Limitations
**Platform Restrictions**: TarkovMonitor Windows-only synchronization client  
**Authentication Scope**: Token-based access limited to user's own data  
**Query Capabilities**: No complex filtering or aggregation endpoints  
**Batch Operations**: Limited bulk data retrieval options

---

## Success Metrics

### Integration Reliability  
**Sync Success Rate**: Target >95% successful synchronization attempts  
**Error Recovery**: Graceful handling of temporary service disruptions  
**Data Consistency**: Minimal discrepancies between app and service data  
**User Experience**: Transparent integration with minimal user intervention

### Performance Targets
**Response Times**: API calls complete within acceptable timeframes  
**Cache Efficiency**: Minimize redundant API requests through intelligent caching  
**Offline Capability**: Extended functionality during service unavailability  
**Resource Usage**: Efficient bandwidth and storage utilization

### User Experience Goals
**Authentication Simplicity**: Streamlined token setup and management  
**Sync Transparency**: Clear status indication for synchronization operations  
**Error Communication**: User-friendly error messages and recovery guidance  
**Data Accuracy**: Reliable progression tracking with minimal manual intervention