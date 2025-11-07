> [!IMPORTANT]
> This page is a Work In Progress for the release of Real Time Mod 2.0.0.

# Page Index
| Section |
| --- |
| [Game Rules](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#-game-rules) |
| `►` [RTM Real Time Enabled](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#-rtm-real-time-enabled) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#-notes) |
| `►` [RTM Offset Minutes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#-rtm-offset-minutes) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#-notes-1) |
| `►` [RTM Total Moon Days](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#-rtm-total-moon-days) |
| `► ►` [Notes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#-notes-2) |


# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#page-index) Game Rules
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Wiki-2.0.0-Pages) |
| --- |

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#page-index) RTM Real Time Enabled
- Machine name: realtimeEnabled
- Description: When enabled, the mod becomes active.
- Category: Updates
- Type: Logic
- Default value: true
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#page-index) Notes
- When true, the mod will set the **"doDaylightCycle"** to false.
- When false, the mod will set the **"doDaylightCycle"** to true.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#page-index) RTM Offset Minutes
- Machine name: realtimeOffsetMinutes
- Description: Allows the time to be shifted. Note: On servers, time is based on the host computer’s system clock.
- Category: Updates
- Type: Number
- Default value: 0
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#page-index) Notes
- The number is in minutes so 60 minutes per hour.
- Mainly use to offset the game time to match local time when running off of a server.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#page-index) RTM Total Moon Days
- Machine name: realtimeTotalMoonDays
- Description: Sets the number of days for each moon phase. A value of 4 closely matches real life.
- Category: Updates
- Type: Number
- Default value: 4
### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules-2.0.0#page-index) Notes
- Requires the value to be 1 or higher.
- The moon phase will last for the amount of days set before changing.
- Set to 4 days to have the moon days act more like real days.
- Set to 1 day to have the moon days act more like vanilla Minecraft.

## realtimeWeatherEnabled
- When true, the mod will set the **"doWeatherCycle"** to false.
- When false, the mod will set the **"doWeatherCycle"** to true.
- When true Real Time Mod will take over the weather system.
- This enables some features like forecasts.

| Values | Description |
| --- | --- |
| true / false | When enabled, the mod controls all weather patterns. |

## realtimeSeasonalWeatherEnabled
- When true the mod will customize the rain, thunder and clear probability based on the IRL month.

| Values | Description |
| --- | --- |
| true / false | When enabled, weather patterns change dynamically based on the current month. |

## realtimeRainChance
- Only used if realtimeWeatherEnabled is enabled and realtimeSeasonalWeatherEnabled is disabled.
- Sets a static probability for your rain/thunder chance.
- This value ranges between 0 and 100 and reflects a % chance.

| Values | Description |
| --- | --- |
| 0 to 100 | Sets the percentage chance (0–100) for rain to occur. |

## realtimeThunderChanceWhenRaining
- Only used if realtimeWeatherEnabled is enabled and realtimeSeasonalWeatherEnabled is disabled.
- Sets a static probability for your thunder chance if the day will rain.
- This value ranges between 0 and 100 and reflects a % chance.
- The % chance is based on the rain percent.
- For example if you have 50% rain, and 50% thunder, you will have 50% clear, 25% rain, and 25% thunder chances.

| Values | Description |
| --- | --- |
| 0 to 100 | Sets the percentage chance (0–100) for a thunderstorm to occur during rain. |

## realtimeUseSouthHemisphere
- When set to true some aspects like seasons, moon phases and other features reflect the southern hemisphere.

| Values | Description |
| --- | --- |
| true / false | When enabled, mechanics are adjusted for the southern hemisphere. |

## realtimeTimeDifficultyMultiplier
- Will multiply the game time by 8 increasing the games [regional difficulty](https://minecraft.wiki/w/Difficulty#Regional_difficulty).

| Values | Description |
| --- | --- |
| 1 to 9 | Sets the percentage chance (0–100) for a thunderstorm to occur during rain. |

# History
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Wiki-2.0.0-Pages) |
| --- |

- ``2.0.0``
  - Added realtimeEnabled game rule.
  - Added realtimeOffsetMinutes game rule.
  - Added realtimeTotalMoonDays game rule.
  - Added realtimeWeatherEnabled game rule.
  - Added realtimeSeasonalWeatherEnabled game rule.
  - Added realtimeRainChance game rule.
  - Added realtimeThunderChanceWhenRaining game rule.
  - Added realtimeUseSouthHemisphere game rule.
  - Added realtimeTimeDifficultyMultiplier game rule.