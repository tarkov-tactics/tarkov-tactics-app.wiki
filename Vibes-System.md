# Vibes System

The Vibes system captures the player's short-term intent for the upcoming raid, directly influencing map selection, POI weighting, and loadout recommendations.

## System Purpose

**Problem**: Players have different mindsets for each raid - sometimes they want safe progression, other times they're willing to risk everything for maximum efficiency.

**Solution**: Vibe selection translates player mood into concrete algorithmic decisions for map routing and gear selection.

## Vibe Definitions

### 💰 Loot Run
*"I want safe, profitable progression with minimal risk"*

#### Characteristics
- **Risk Tolerance**: Low - survival rate prioritized
- **Time Investment**: Medium - efficient routes preferred
- **Budget**: Low - cheap gear to minimize loss
- **Objective**: Rouble/hour optimization and safe quest completion

#### Map Selection Criteria
Maps must be filtered and ranked based on safety factors:
- **Goon Avoidance**: Exclude maps with goon spawn possibilities
- **PMC Density**: Prefer maps with low player traffic (under 30% average)
- **Extract Reliability**: Require maps with consistent, accessible extracts
- **Loot Efficiency**: Prioritize high loot density relative to map size
- **Final Ranking**: Sort by estimated rouble value per minute potential

#### POI Weighting
- **Primary**: High ₽/slot value items
- **Secondary**: Hideout upgrade materials  
- **Avoided**: Boss areas, high-traffic chokepoints
- **Key Preference**: Accessible without rare keys

#### Loadout Philosophy
- **Weapon**: Budget rifles, focus on reliability over meta
- **Armor**: Class 3-4, prioritize durability over protection
- **Rig**: Maximum storage slots for loot capacity
- **Meds**: Basic healing, focus on bleeding/fracture treatment

### ⚔️ PvP / Mixed
*"I want maximum quest progress regardless of risk"*

#### Characteristics  
- **Risk Tolerance**: High - accepts PvP encounters for efficiency
- **Time Investment**: Variable - quest completion prioritized
- **Budget**: High - meta gear based on available traders
- **Objective**: Quest completion rate optimization

#### Map Selection Criteria
Maps are prioritized purely by quest objective efficiency:
- **Quest Density Calculation**: Active quest objectives per unit of map area
- **Minimum Threshold**: Must have at least one active quest objective
- **Ranking**: Sort by highest objective density regardless of risk factors
- **No Safety Filters**: Accept high-risk maps if quest-efficient

#### POI Weighting  
- **Primary**: Active quest objective locations
- **Secondary**: Boss areas if quest-relevant
- **Tertiary**: High-value loot as opportunity targets
- **Key Strategy**: Use required keys, acquire missing ones

#### Loadout Philosophy
- **Weapon**: Meta builds optimized for current trader levels
- **Armor**: Best available protection within budget
- **Rig**: Balanced storage vs. protection
- **Meds**: Full medical kit, include combat stims

### 👹 Boss Rush
*"I'm hunting specific bosses regardless of other considerations"*

#### Characteristics
- **Risk Tolerance**: Very High - boss encounters are inherently dangerous
- **Time Investment**: High - may require multiple raids per boss
- **Budget**: Variable - optimized for specific boss types
- **Objective**: Boss elimination and unique loot acquisition

#### Map Selection Criteria
Maps are selected based entirely on boss hunting optimization:
- **Target Selection**: Player chooses which bosses to hunt (single or multiple)
- **Map Filtering**: Only include maps where target bosses can spawn
- **Spawn Chance Aggregation**: Calculate total spawn probability for target bosses per map
- **Ranking**: Prioritize maps with highest combined spawn chances
- **No Other Factors**: Ignore loot value, quest density, or safety considerations

#### POI Weighting
- **Primary**: Boss spawn locations and patrol routes
- **Secondary**: Quest items at boss locations
- **Tertiary**: Escape routes from boss areas
- **Key Strategy**: Acquire boss area keys, plan extraction routes

#### Loadout Philosophy Per Boss Type
- **Gluhar**: Long-range scope, armor-piercing ammo
- **Killa**: Close-quarters setup, leg-meta consideration  
- **Reshala**: Balanced mid-range, multiple target capability
- **Sanitar**: Medical supplies for poison treatment
- **Tagilla**: Melee resistance, crowd control options

---

## Vibe Processing Engine

### Input Validation Requirements
The system must validate that player state supports the selected vibe:
- **Gear Requirements**: Ensure player has minimum equipment for vibe demands
- **Trader Access**: Verify access to required trader levels for loadout recommendations
- **Key Ownership**: Validate key availability for restricted POI access
- **Skill Prerequisites**: Check if player skill levels support vibe strategy

### Map Scoring Approach
Map scoring combines multiple weighted factors:
- **Vibe-Specific Base Score**: Primary scoring based on vibe criteria
- **Goal Relevance Multiplier**: How well the map supports active goal progression
- **Player Adaptation**: Adjustments based on player skill level and survival rates
- **Contextual Modifiers**: Time-based and situational adjustments

### Dynamic Adjustments

#### Player Skill Adaptation
- **Survival Rate**: Low survival → bias toward safer options within vibe
- **PMC Level**: Higher level → access to better gear/maps
- **Quest Progress**: Near-completion → prioritize specific maps

#### Time-Based Modifications
- **Raid Hours**: Peak times → adjust PMC density expectations
- **Wipe Stage**: Early wipe → different loot priorities
- **Event Periods**: Special events → temporary map/boss adjustments

---

## Vibe Integration Points

### Goal System Integration
Different vibes optimize for the same goal differently:

**Prestige Goal Example**:
- **Loot Run**: Focus on rouble requirements and safe hideout items
- **PvP**: Aggressive quest completion for faster progression
- **Boss Rush**: Target bosses that drop prestige-required items

### Loadout Generator Integration
Vibes provide constraints for gear optimization:
- **Budget Allocation**: Different vibes allocate budget differently between weapon/armor/gear
- **Risk Tolerance**: Influences protection vs. mobility trade-offs
- **Storage Priority**: Loot Run prioritizes storage, PvP prioritizes protection
- **Weapon Class Preference**: Each vibe favors different weapon types
- **Trader Level Constraints**: Must respect available trader access

### POI Scoring Integration
Vibes modify how Points of Interest are evaluated:
- **Base Value Adjustment**: Each vibe weighs POI base value differently
- **Risk Multipliers**: Loot Run penalizes high-risk POIs, Boss Rush rewards them
- **Access Modifiers**: Key requirements impact scoring based on vibe tolerance
- **Goal Relevance Bonus**: POIs supporting active goals receive additional weight

---

## Future Vibe Extensions

### Additional Vibes
- **📈 Skill Training**: Optimize for specific skill leveling
- **🗝️ Key Farming**: Focus on acquiring rare keys
- **🎯 Achievement Hunting**: Target specific achievement requirements
- **👥 Group Play**: Optimize for squad-based objectives

### Vibe Customization
- **Risk Slider**: Fine-tune risk tolerance within vibes
- **Time Constraints**: Optimize for available play time
- **Learning Mode**: Extra information for new players

### Vibe Analytics
- **Success Rate Tracking**: Monitor vibe effectiveness per player
- **Adaptation Suggestions**: Recommend vibe changes based on patterns
- **Community Data**: Compare vibe success rates across players