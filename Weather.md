> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.0.0`` and up.

# Page Index
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

| Sections |
| --- |
| [Overview](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#-overview) |
| `►` [Enabling Weather](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#-enabling-weather) |
| `►` [Temperature](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#-temperature) |
| `►` [Seasonal Weather](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#-seasonal-weather) |
| [History](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#-history) |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#page-index) Overview
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

Weather has a few features to it, from temperature to seasonal weather and even the ability to disable it completely. It's vary customizable too, it's also possible to make it random per day having a random % of rain and thunder chance. Let's take a look at what can be done with this feature!

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#page-index) Enabling Weather
By default weather will be enabled, it will auto calculate the weeks weather in advance. Each day has it's own static weather event, this can be from clear, rain, or thunder. If this is set to false then the game will have control over the weather. It is also worth noting that the [doWeatherCycle](https://minecraft.wiki/w/Game_rule#doWeatherCycle) is disabled when the [realtimeWeatherEnabled](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-weather-enabled) is set to true. This is to allow Real Time Mod control over the weather cycle. If you remove the mod you can disable our game rule or set back the doWeatherCycle manually either method will work.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#page-index) Temperature
Weather also impacts local temperature for entities, players and blocks. This has already been explained in detail on the [temperature wiki page](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Temperature). But in short clear weather will have 0 degree impact on the local temperature. Raining has -2 or -4 depending on the climate snowy areas will have -4 when it rains. For thunder this can be -4 or -8, when it's snowing its -8 degrees Celsius

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#page-index) Seasonal Weather
It's also possible to have dynamic weather based on the real life season. If [realtimeSeasonalWeatherEnabled](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-seasonal-weather-enabled) is set to true, each month will have it's own pre defined weather pattern. See below for the percent chance of each season.

| Month | Clear | Rain | Thunder instead of rain! |
| --- | --- | --- | --- |
| Spring | 40% | 60% | 40% |
| Summer | 75% | 25% | 60% |
| Fall | 55% | 45% | 50% |
| Winter | 30% | 70% | 25% |

Season depends on what value the [realtimeUseSouthHemisphere](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Rules#-rtm-use-south-hemisphere) game rule is set to.
  
Northern Hemisphere: (set to false)
| Season | Min Month | Max Month |
| --- | --- | --- |
| Spring | 2 | 4 |
| Summer | 5 | 7 |
| Fall | 8 | 10 |
| Winter | 11 | 1 |

Southern Hemisphere: (set to true)
| Season | Min Month | Max Month |
| --- | --- | --- |
| Spring | 8 | 10 |
| Summer | 11 | 1 |
| Fall | 2 | 4 |
| Winter | 5 |  7 |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather#page-index) History
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

- `2.0.0`
  - Added weather mechanics.