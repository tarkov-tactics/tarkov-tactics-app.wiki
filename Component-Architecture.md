# Component Architecture

Detailed design of the core processing engines that power Tarkov-Tactics recommendations.

## Engine Overview

The application consists of **five core engines** that work together to transform raw data into actionable raid recommendations:

```
Player Data + Game Data + Goal Selection + Vibe Selection
                    ↓
┌─────────────────────────────────────────────────────────────┐
│                   Processing Pipeline                        │
│                                                             │
│  Item Priority → POI Score → Vibe Router → Loadout Gen     │
│     Engine        Engine      Engine        Engine         │
└─────────────────────────────────────────────────────────────┘
                    ↓
            Next Raid Dashboard
```

---

## Item Priority Engine

### Purpose
Calculate importance scores for each item type relative to active goal progression.

### Algorithm Foundation
Based on the **RatScanner priority algorithm** (MIT licensed) with extensions for goal-specific weighting and Tarkov-Tactics requirements.

### Scoring Components

| Component | Purpose | Weight Range | Calculation Basis |
|-----------|---------|--------------|-------------------|
| **Task Usage** | Quest requirement priority | 10-40 points | Immediate vs. future need assessment |
| **Hideout Usage** | Station upgrade requirements | 5-25 points | Hideout construction dependencies |
| **Goal Bonus** | Goal-specific multipliers | 10-50 points | Prestige/Kappa/Story specific items |
| **Slot Value** | Rouble efficiency | 0.001-2 points | Market value per inventory slot |

### Processing Requirements
- **Immediate Need Detection**: Identify items required for next unlockable objectives
- **Proximity Weighting**: Items closer to completion receive higher priority
- **Dependency Analysis**: Account for items that unlock multiple requirements
- **Goal Context**: Adapt scoring based on active goal type (prestige, kappa, etc.)

### Output Specification
Priority scores with reasoning explanations for each item, updated when player state or goal changes.

---

## POI Score Engine

### Purpose  
Rate map Points of Interest based on loot potential, accessibility, and risk factors.

### Clustering Methodology
**Container Grouping**: Group nearby loot containers into logical POI clusters based on spatial proximity and access routes.

**Scoring Factors**:
- **Loot Score**: Expected item value based on container types and spawns
- **Access Score**: Key requirements and positioning relative to extracts  
- **Risk Score**: Boss spawns, PMC traffic patterns, and exposure factors

### Cluster Analysis Process
1. **Spatial Clustering**: Group containers within practical movement distance
2. **Loot Density Calculation**: Estimate expected value per cluster
3. **Access Assessment**: Evaluate key requirements and extract distance
4. **Risk Evaluation**: Factor in boss spawns and player traffic data
5. **Composite Scoring**: Combine factors with vibe-specific weightings

### Constraints
- **Cluster Radius**: Configurable maximum distance for POI grouping
- **Minimum Viability**: Clusters must meet minimum expected value thresholds
- **Key Dependencies**: Account for player key ownership in accessibility scoring
- **Map Coverage**: Ensure representative POI distribution across map areas

---

## Vibe Router Engine

### Purpose
Transform goal gaps and vibe selection into map recommendations and POI prioritization using strategy pattern implementation.

### Strategy Definitions

#### Loot Run Strategy
**Selection Criteria**:
- Zero goon spawn probability on selected maps
- PMC density below safety threshold (typically 30%)
- Multiple reliable extract options available
- High loot-to-area ratio for efficiency

**Optimization Targets**:
- Rouble per hour maximization
- Survival rate prioritization  
- Safe quest completion when possible
- Minimal gear investment requirements

#### PvP Mixed Strategy
**Selection Criteria**:
- Highest quest objective density per map area
- Active objectives present (minimum threshold)
- No safety filtering applied
- Risk tolerance acceptable for efficiency gains

**Optimization Targets**:
- Maximum quest progress per raid
- Aggressive completion regardless of risk
- Meta gear utilization for effectiveness
- Time efficiency over safety considerations

#### Boss Rush Strategy
**Selection Criteria**:
- Target boss spawn probability above threshold
- Boss spawn location accessibility
- Combined spawn chances for multi-boss hunts
- No consideration for other map factors

**Optimization Targets**:
- Boss encounter probability maximization
- Boss-specific loadout optimization
- Unique loot acquisition opportunities
- Completion of boss-related objectives

### Decision Framework
Each strategy provides distinct map scoring, POI prioritization, and risk assessment algorithms tailored to the specific player intent.

---

## Loadout Generator Engine

### Purpose
Generate gear recommendations optimized for vibe constraints, player budget, and trader access levels.

### Optimization Framework

#### Weapon Selection
**Integration Point**: External weapon optimization algorithms (tarkov-weapon-optimizer fork)
**Constraints**: Budget allocation, trader level access, vibe-specific requirements
**Optimization Targets**: Recoil control, ergonomics, damage output based on vibe priorities

#### Armor Selection  
**Selection Criteria**: Protection level vs. mobility trade-offs per vibe
**Budget Considerations**: Vibe-dependent allocation percentages
**Risk Adaptation**: Higher protection for PvP, mobility for Loot Run

#### Equipment Optimization
**Storage Prioritization**: Rig selection based on expected loot volume
**Medical Supplies**: Vibe-appropriate medical kit composition
**Utility Items**: Keys, tools, and consumables based on selected POIs

### Budget Allocation Strategy

| Vibe | Weapon % | Armor % | Equipment % | Optimization Priority |
|------|----------|---------|-------------|----------------------|
| **Loot Run** | 30% | 40% | 30% | Storage > Protection > Damage |
| **PvP Mixed** | 50% | 35% | 15% | Damage > Protection > Storage |
| **Boss Rush** | 60% | 30% | 10% | Damage > Protection > Mobility |

### Constraints
- **Trader Access**: Filter available items by current trader loyalty levels
- **Budget Limits**: Hard limits based on player resources and vibe settings
- **Vibe Requirements**: Different optimization priorities and constraints per vibe
- **Player Adaptation**: Adjust recommendations based on survival rate and skill level

---

## Processing Pipeline Integration

### Data Flow Sequence
1. **Item Priority Engine**: Process active goal requirements into item priority scores
2. **POI Score Engine**: Evaluate map locations using item priorities and vibe constraints  
3. **Vibe Router**: Select optimal map and POI subset using strategy-specific criteria
4. **Loadout Generator**: Create gear recommendations for selected map and vibe
5. **Dashboard Assembly**: Combine recommendations into user-facing dashboard

### Integration Points
**Goal-Vibe Interaction**: Different vibes optimize the same goal through different approaches
**Priority Propagation**: Item priorities flow through POI scoring and influence map selection  
**Budget Coordination**: Vibe router informs loadout generator of appropriate spending levels
**Risk Assessment**: Consistent risk evaluation across POI scoring and loadout selection

### Performance Considerations
**Caching Strategy**: Cache expensive calculations with goal/vibe-specific invalidation
**Lazy Evaluation**: Compute scores only for viable options (available maps, affordable gear)
**Parallel Processing**: Independent engine calculations can be parallelized
**Progressive Enhancement**: Show basic recommendations quickly, refine with additional processing

---

## Engine Output Specifications

### Item Priority Engine Output
- **Priority Score**: Numerical ranking (0-200+ range)
- **Reasoning**: Explanation of score components (task/hideout/goal factors)
- **Urgency Level**: Immediate/soon/future categorization
- **Goal Relevance**: How item supports active goal completion

### POI Score Engine Output  
- **Cluster Definition**: Container groupings with center coordinates
- **Expected Value**: Estimated rouble potential per cluster
- **Access Requirements**: Key needs and skill requirements
- **Risk Assessment**: Boss spawn probability and PMC encounter likelihood

### Vibe Router Output
- **Map Recommendation**: Single optimal map with selection reasoning
- **POI Subset**: 3-5 highest scoring clusters for recommended map
- **Risk Profile**: Overall raid risk assessment and mitigation suggestions
- **Time Estimate**: Expected raid duration and success probability

### Loadout Generator Output
- **Complete Loadout**: Weapon, armor, rig, medical supplies, utilities
- **Cost Breakdown**: Budget allocation and total cost calculation
- **Optimization Explanation**: Why specific items were selected
- **Alternative Options**: Secondary choices if primary items unavailable

---

## Error Handling and Constraints

### Data Quality Requirements
**Missing Data Handling**: Graceful degradation when API data is incomplete
**Invalid State Detection**: Identify and handle corrupted player state
**Goal Consistency**: Ensure active goals are achievable with current player state
**Budget Validation**: Verify loadout costs are within player means

### Performance Constraints
**Response Time**: Dashboard generation must complete within acceptable timeframes
**Memory Usage**: Efficient processing of large datasets (items, quests, maps)
**Cache Invalidation**: Timely updates when underlying data changes
**Error Recovery**: Automatic fallback to cached or simplified recommendations

### User Experience Requirements
**Reasoning Transparency**: Clear explanations for all recommendations
**Consistency**: Similar inputs should produce similar outputs
**Adaptability**: Graceful adaptation to player progression and changing goals
**Fallback Options**: Alternative recommendations when primary choices are unavailable