> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.11.0`` and up.

# Page Index
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

| Section |
| --- |
| [Game Rules](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-game-rules) |
| `►` [RTM Real Time Enabled](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-real-time-enabled) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes) |
| `►` [RTM Offset Minutes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-offset-minutes) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-1) |
| `►` [RTM Total Moon Days](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-total-moon-days) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-2) |
| `►` [RTM Weather Enabled](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-weather-enabled) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-3) |
| `►` [RTM Seasonal Weather Enabled](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-seasonal-weather-enabled) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-4) |
| `►` [RTM Use South Hemisphere](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-use-south-hemisphere) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-5) |
| `►` [RTM Rain Chance](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-rain-chance) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-6) |
| `►` [RTM Thunder Chance When Raining](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-thunder-chance-when-raining) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-7) |
| `►` [RTM Time Difficulty Multiplier](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-time-difficulty-multiplier) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-8) |
| `►` [RTM Player Temperature Effects](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-player-temperature-effects) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-9) |
| `►` [RTM Entity Temperature Effects](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-entity-temperature-effects) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-10) |
| `►` [RTM Use Advancement Reward Loot](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-use-advancement-reward-loot) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-notes-11) |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Game Rules
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Real Time Enabled
- Machine name: realtimeEnabled
- Description: When enabled, the mod becomes active.
- Category: Updates
- Type: Logic
- Default value: true
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- When true, the mod will set the **"doDaylightCycle"** to false.
- When false, the mod will set the **"doDaylightCycle"** to true.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Offset Minutes
- Machine name: realtimeOffsetMinutes
- Description: Allows the time to be shifted. Note: On servers, time is based on the host computer’s system clock.
- Category: Updates
- Type: Number
- Default value: 0
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- The number is in minutes so 60 minutes per hour.
- Mainly use to offset the game time to match local time when running off of a server.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Total Moon Days
- Machine name: realtimeTotalMoonDays
- Description: Sets the number of days for each moon phase. A value of 4 closely matches real life.
- Category: Updates
- Type: Number
- Default value: 4
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- Requires the value to be 1 or higher.
- The moon phase will last for the amount of days set before changing.
- Set to 4 days to have the moon days act more like real days.
- Set to 1 day to have the moon days act more like vanilla Minecraft.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Weather Enabled
- Machine name: realtimeWeatherEnabled
- Description: When enabled, the mod controls all weather patterns.
- Category: Updates
- Type: Logic
- Default value: true
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- When true, the mod will set the **"doWeatherCycle"** to false.
- When false, the mod will set the **"doWeatherCycle"** to true.
- When true Real Time Mod will take over the weather system.
- This enables some features like forecasts.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Seasonal Weather Enabled
- Machine name: realtimeSeasonalWeatherEnabled
- Description: When enabled, weather patterns change dynamically based on the current month.
- Category: Updates
- Type: Logic
- Default value: true
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- When true the mod will customize the rain, thunder and clear probability based on the IRL month.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Use South Hemisphere
- Machine name: realtimeUseSouthHemisphere
- Description: When enabled, mechanics are adjusted for the southern hemisphere.
- Category: Updates
- Type: Logic
- Default value: false
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- When set to true some aspects like seasons, moon phases and other features reflect the southern hemisphere.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Rain Chance
- Machine name: realtimeRainChance
- Description: Sets the percentage chance (0–100) for rain to occur.
- Category: Updates
- Type: Number
- Default value: 50
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- Only used if realtimeWeatherEnabled is enabled and realtimeSeasonalWeatherEnabled is disabled.
- Sets a static probability for your rain/thunder chance.
- This value ranges between 0 and 100 and reflects a percent chance.
- Thunder chance will be within this percent.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Thunder Chance When Raining
- Machine name: realtimeThunderChanceWhenRaining
- Description: Sets the percentage chance (0–100) for a thunderstorm to occur during rain.
- Category: Updates
- Type: Number
- Default value: 50
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- Only used if realtimeWeatherEnabled is enabled and realtimeSeasonalWeatherEnabled is disabled.
- Sets a static probability for your thunder chance if the day will rain.
- This value ranges between 0 and 100 and reflects a % chance.
- The % chance is based on the rain percent.
- For example if you have 50% rain, and 50% thunder, you will have 50% clear, 25% rain, and 25% thunder chances.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Time Difficulty Multiplier
- Machine name: realtimeTimeDifficultyMultiplier
- Description: Sets the regional difficulty level. Higher values increase difficulty. Valid range: 1–9.
- Category: Updates
- Type: Number
- Default value: 4
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- Will multiply the game time by 8 increasing the games [regional difficulty](https://minecraft.wiki/w/Difficulty#Regional_difficulty).

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Player Temperature Effects
- Machine name: realtimePlayerTemperatureEffectsEnabled
- Description: When enabled, players take damage once exposure effects expire.
- Category: Updates
- Type: Logic
- Default value: true
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- When enabled players will have to manage their own temperature levels.
- Things like potions, armor enchantments, and armor types will effect fortitude.
- Biomes, seasons, weather and other temperature factors will impact the players temperature.
- Crafting Coolers and Heaters can help moderate the players temperature.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Entity Temperature Effects
- Machine name: realtimeEntityTemperatureEffectsEnabled
- Description: When enabled, entities take damage once exposure effects expire.
- Category: Updates
- Type: Logic
- Default value: true
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- When enabled players will have to manage pets and livestock temperature levels.
- Things like potions will effect fortitude.
- Biomes, seasons, weather and other temperature factors will impact the entities temperature.
- Crafting Coolers and Heaters can help moderate the entities temperature.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) RTM Use Advancement Reward Loot
- Machine name: realtimeUseAdvancementRewardLoot
- Description: If enabled, players will be given reward loot when they complete advancements.
- Category: Updates
- Type: Logic
- Default value: false
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) Notes
- When enabled players will get the loot like in earlier releases of the mod when they reach milestones times.
- When disabled players will not get the loot when they reach milestone times and get the achievements.

# History
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |
- ``2.11.0``
  - Added realtimeUseAdvancementRewardLoot game rule.
- ``2.0.0``
  - Added realtimeEnabled game rule.
  - Added realtimeOffsetMinutes game rule.
  - Added realtimeTotalMoonDays game rule.
  - Added realtimeWeatherEnabled game rule.
  - Added realtimeSeasonalWeatherEnabled game rule.
  - Added realtimeUseSouthHemisphere game rule.
  - Added realtimeRainChance game rule.
  - Added realtimeThunderChanceWhenRaining game rule.
  - Added realtimeTimeDifficultyMultiplier game rule.
  - Added realtimePlayerTemperatureEffectsEnabled game rule.
  - Added realtimeEntityTemperatureEffectsEnabled game rule.