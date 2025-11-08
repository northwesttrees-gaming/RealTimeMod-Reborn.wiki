> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.0.0`` and up.

# Page Index
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

| Sections |
| --- |
| [Fortitude](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-fortitude) |
| `►` [Cold Fortitude Attribute](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-cold-fortitude-attribute) |
| `►` [Hot Fortitude Attribute](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-hot-fortitude-attribute) |
| `►`  [Attribute Conditions](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-attribute-conditions) |
| `► ►` [Armor Type Fortitude](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-armor-type-fortitude) |
| `► ►` [Enchantments Fortitude](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-enchantments-fortitude) |
| `► ►` [Potion Fortitude](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-potion-fortitude) |
| [History](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-history)

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#page-index) Fortitude
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#page-index) Cold Fortitude Attribute
Cold fortitude allows players to adjust there minimum safe temperature range through means such as potions, enchantments, and armor types.
- Default base value: 0
- Min value: 0
- Max value: 1024
- Sentiment: Positive
- Scope: Entities and players

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#page-index) Hot Fortitude Attribute
Hot fortitude allows players to adjust there maximum safe temperature range through means such as potions, enchantments, and armor types.
- Default base value: 0
- Min value: 0
- Max value: 1024
- Sentiment: Positive
- Scope: Entities and players

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#page-index) Attribute Conditions
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#page-index) Armor Type Fortitude
Armor points are combined for each slot then divided by 4 and rounded up for the final value.

```md
# Points
Helmet = 5
Chestplate = 7
Leggings = 7
Boots = 4
# Totals
Total points = 23
Total divided = 5.75
Total Rounded = 6
# Math
Fortitude bonus = roof(Points / 4)
```

| Armor type | Fortitude | Cold Tag | Hot Tag |
| --- | --- | --- | --- |
| Boots | +4 | real_time_mod:cold_fortitude/excellent | real_time_mod:hot_fortitude/excellent |
| Boots | +2 | real_time_mod:cold_fortitude/good | real_time_mod:hot_fortitude/good |
| Boots | +0 | real_time_mod:cold_fortitude/normal | real_time_mod:hot_fortitude/normal |
| Boots | -2 | real_time_mod:cold_fortitude/poor | real_time_mod:hot_fortitude/poor |
| Boots | -4 | real_time_mod:cold_fortitude/awful | real_time_mod:hot_fortitude/awful |
| Chestplate | +9 | real_time_mod:cold_fortitude/excellent | real_time_mod:hot_fortitude/excellent |
| Chestplate | +7 | real_time_mod:cold_fortitude/good | real_time_mod:hot_fortitude/good |
| Chestplate | +0 | real_time_mod:cold_fortitude/normal | real_time_mod:hot_fortitude/normal |
| Chestplate | -7 | real_time_mod:cold_fortitude/poor | real_time_mod:hot_fortitude/poor |
| Chestplate | -9 | real_time_mod:cold_fortitude/awful | real_time_mod:hot_fortitude/awful |
| Helmet | +5 | real_time_mod:cold_fortitude/excellent | real_time_mod:hot_fortitude/excellent |
| Helmet | +3 | real_time_mod:cold_fortitude/good | real_time_mod:hot_fortitude/good |
| Helmet | +0 | real_time_mod:cold_fortitude/normal | real_time_mod:hot_fortitude/normal |
| Helmet | -3 | real_time_mod:cold_fortitude/poor | real_time_mod:hot_fortitude/poor |
| Helmet | -5 | real_time_mod:cold_fortitude/awful | real_time_mod:hot_fortitude/awful |
| Leggings | +7 | real_time_mod:cold_fortitude/excellent | real_time_mod:hot_fortitude/excellent |
| Leggings | +5 | real_time_mod:cold_fortitude/good | real_time_mod:hot_fortitude/good |
| Leggings | +0 | real_time_mod:cold_fortitude/normal | real_time_mod:hot_fortitude/normal |
| Leggings | -5 | real_time_mod:cold_fortitude/poor | real_time_mod:hot_fortitude/poor |
| Leggings | -7 | real_time_mod:cold_fortitude/awful | real_time_mod:hot_fortitude/awful |

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#page-index) Enchantments Fortitude
Each level of enchantment for each armor slot will allow fortitude for 1 degree C.  
Enchantment points are combined for each slot then divided by 4 and rounded up for the final value.

```md
# Enchantment Level
Helmet = 5
Chestplate = 3
Leggings = 4
Boots = 1
# Totals
Total level = 13
Total divided = 3.25
Total Rounded = 4
# Math
Fortitude bonus = roof(Level / 4)
```

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#page-index) Potion Fortitude
Each potion amplifier level will provide 1 degree C of fortitude. A potion with an amplifier of 4 will provide 5 degrees difference. Unlike the other effects above this value is not divided by 4.  
  
You can read more about these potions on the [Frost-Resistance](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Potion:-Frost-Resistance) and [Heat-Resistance](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Potion:-Heat-Resistance) wiki pages.

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#page-index) History
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

- `2.0.0`
  - Added the "Cold Fortitude" attribute.
  - Added the "Hot Fortitude" attribute.
  - Added fortitude enchantment modifiers for attributes.
  - Added fortitude potions modifiers for attributes.
  - Added fortitude armor tag modifiers for attributes.