> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.0.0`` and up.

# Page Index
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

| Section |
| --- |
| [Overview](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#-overview) |
| `►` [How Time Works](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#-how-time-works) |
| `►` [Calculations](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#-calculations) |
| `►` [Time Shifting](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#-time-shifting) |
| `►` [Moon Phases](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#-moon-phases) |
| `►` [Reginal Difficulty](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#-reginal-difficulty) |
| `►` [Temperature](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#-temperature) |
| [History](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#-history) |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#page-index) Overview
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

Time has several features and mechanics that we will look at today. Time will update every IRL second or roughly every 20 game ticks.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#page-index) How Time Works
In Real Time Mod time by default matches the computers time. This happens on the games side not client side as time is a world event. In the case of the mod being run on a server time will match the console time not the players time. When used with LAN connections it will be the computer hosting the world for the LAN session.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#page-index) Calculations
In the game one hour in Minecraft is equal to one thousand (1,000) game ticks there is 24,000 ticks in one day. Also the beginning of the day does not start at 12:00 AM like we are used to in real life but rather it starts at 6 AM. The mod takes the calculations into account. The mod also disables Minecraft's the [doDaylightCycle](https://minecraft.wiki/w/Game_rule#doDaylightCycle) game rule when [realtimeEnabled](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-real-time-enabled) is enabled.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#page-index) Time Shifting
For servers and game creation it's possible to shift the time 24 hours back or forward using the [realtimeOffsetMinutes](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-offset-minutes) game rule, this is measured in minutes so 60 minutes will equal 1 hour in real time. This value can be both a negative or positive number, negative values go back in time where positive values go forward in time.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#page-index) Moon Phases
In Minecraft each moon phase is based on the time that has passed for game time, so every day has a new day. Though we have also taken this into account had have made it possible to set the moon day cycle to override this mechanics, this makes moon days last a set number of days that the player specifies. Though real life moon cycles last 29.53 days for one full cycle or 3.69 per 1 phase. It's not possible to use game rules with decimal points so the closest number would be 4 days which is only 2.47 days more then real life moon cycles. This of course can be controlled using the [realtimeTotalMoonDays](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-total-moon-days) game rule.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#page-index) Reginal Difficulty
We also have taken [reginal difficulty](https://minecraft.wiki/w/Difficulty#Regional_difficulty) into account this can be controlled through game rules too. The way this Minecraft mechanic works normally is the longer the days are in the game the harder the difficulty gets in the given area, there is a lot of factors with reginal difficulty but time is being controlled so we needed to add a way for players to control this mechanics. This is where [realtimeTimeDifficultyMultiplier](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#page-index) game rule comes into play. Setting this value between 1 and 9 will offset the time buy the needed time to increase or decrease the maximum difficulty for this mechanic. In short the maximum game difficulty when the time reaches 1,512,000 ticks or 63 days so with this in mind 7 days is 1 level if we increase that value to 9 we get 1,512,000 ticks or 9 weeks.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#page-index) Temperature
As a side note time of day also impacts the temperature in the world, The coldest time is at 2 AM (2:00) and the hottest time is at 2 PM (14:00). Temperature changes between -5 and +5 degrees Celsius. For more on the temperature mechanics you can find a full detailed break down of how it all works [on this page](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Temperature).

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Time#page-index) History
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

- `2.0.0`
  - Fixed math calculation from version 1.
  - Readded the time system.