> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.0.0`` and up.

> [!IMPORTANT]
> This page is still being worked on!

# Page Index
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

| Sections |
| --- |
| [Fortitude](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Temperature#-overview) |
| `►` [Cold Fortitude Attribute](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Temperature#-base) |

# Overview

The temperature system in the Real Time Mod is a complex topic to cover as there are many parts. There are global and local based temperature mechanics, global mechanics are things that effect the entire world without a specific position where local are localized based around a set position such as a block, player or entity. We will be diving into all these factors in this page.

## Base
Lets start with the base temperature. The base temperature is the temperature that is the foundation for all other temperature to build on to.  
  
This temperature value has two parts and is based on if the game rule [Seasonal Weather Enabled]() is set to true. If it's true then each month will have it's own base temperature and it's own minimum and maximum temperature ranges.  
  
IF the game rule is false then the temperature will be more dynamic.  
  
### Game Rule Disabled
If the game rule is disabled then the math will randomly select a temperature first by the lowest temperature possible and then by the highest temperature possible then finally a random base temperature is chosen from the min and max integer for that day.  
  
Math:
```
Math: base + random(min, max)
===============================
Min = 7 + random(-19, 11)
Max = 25 + (-7, 6)
Temperature = random(Min, Max)
```
| | Lowest Celsius | Highest Celsius | Lowest Fahrenheit | Highest Fahrenheit |
| --- | --- | --- |  --- | --- |
| Min | -12 | 18 | 10.4 | 64.4 |
| Max | 18 | 31 | 64.4 | 87.8 |
| Temperature | -12 | 31 | 10.4 | 87.8 |

### Game Rule Enabled
If the game rule is enabled then each month will have it's own base, min, and max temperature range below is a quick chart.

```
Math: base + random(min, max)
=========================================
Mar: Temperature = 9 + random(-6, 10)
Apr: Temperature = 14 + random(-6 + 8)
May: Temperature = 16 + random(-6 + 8)
Jun: Temperature = 18 + random(-7 + 9)
Jul: Temperature = 25 + random(-7 + 6)
Aug: Temperature = 22 + random(-6 + 6)
Sep: Temperature = 19 + random(-6 + 7)
Oct: Temperature = 13 + random(-5 + 8)
Nov: Temperature = 9 + random(-5 + 5)
Dec: Temperature = 8 + random(-10 + 4)
Jan: Temperature = 7 + random(-19 + 2)
Feb: Temperature = 9 + random(-6 + 9)
```
| | Lowest Celsius | Highest Celsius | Lowest Fahrenheit | Highest Fahrenheit |
| --- | --- | --- | --- | --- |
| Mar | 3 | 19 | 37.4 | 66.2 |
| Apr | 8 | 22 | 46.4 | 71.6 |
| May | 10 | 24 | 50.0 | 75.2 |
| Jun | 11 | 27 | 51.8 | 80.6 |
| Jul | 18 | 31 | 64.4 | 87.8 |
| Aug | 16 | 28 | 60.8 | 82.4 |
| Sep | 13 | 26 | 55.4 | 78.8 |
| Oct | 8 | 21 | 46.4 | 69.8 |
| Nov | 4 | 14 | 39.2 | 57.2 |
| Dec | -2 | 12 | 28.4 | 53.6 |
| Jan | -8 | 9 | 17.6 | 48.2 |
| Feb | 1 | 14 | 33.8 | 57.2 |

## Time
Time temperature is a global temperature modifier that is combined with the base temperature.

```
Temperature = 5 * cos(2 * π * (((World Time MOD 24000) - 8000) / 24000)
```

| Ticks | Time 12h | Time 24h | Celsius | Fahrenheit |
| --- | --- | --- | --- | --- |
| 0 | 06:00 AM | 6:00 | -2.50 | 27.5 |
| 1,000 | 07:00 AM | 7:00 | -1.29 | 29.6 |
| 2,000 | 08:00 AM | 8:00 | 0.00 | 32.0 |
| 3,000 | 09:00 AM | 9:00 | 1.29 | 34.3 |
| 4,000 | 10:00 AM | 10:00 | 2.50 | 36.5 |
| 5,000 | 11:00 AM | 11:00 | 3.54 | 38.3 |
| 6,000 | 12:00 PM | 12:00 | 4.33 | 39.7 |
| 7,000 | 01:00 PM | 13:00 | 4.83 | 40.6 |
| 8,000 | 02:00 PM | 14:00 | 5.00 | 41.0 |
| 9,000 | 03:00 PM | 15:00 | 4.83 | 40.6 |
| 10,000 | 04:00 PM | 16:00 | 4.33 | 39.7 |
| 11,000 | 05:00 PM | 17:00 | 3.54 | 38.3 |
| 12,000 | 06:00 PM | 18:00 | 2.50 | 36.5 |
| 13,000 | 07:00 PM | 19:00 | 1.29 | 34.3 |
| 14,000 | 08:00 PM | 20:00 | 0.00 | 32.0 |
| 15,000 | 09:00 PM | 21:00 | -1.29 | 29.6 |
| 16,000 | 10:00 PM | 22:00 | -2.50 | 27.5 |
| 17,000 | 11:00 PM | 23:00 | -3.54 | 25.6 |
| 18,000 | 12:00 AM | 0:00 | -4.33 | 24.2 |
| 19,000 | 01:00 AM | 1:00 | -4.83 | 23.3 |
| 20,000 | 02:00 AM | 2:00 | -5.00 | 23.0 |
| 21,000 | 03:00 AM | 3:00 | -4.83 | 23.3 |
| 22,000 | 04:00 AM | 4:00 | -4.33 | 24.2 |
| 23,000 | 05:00 AM | 5:00 | -3.54 | 25.6 |