> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.0.0`` and up.

# Page Index
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

| Sections |
| --- |
| [Forecast](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-forecast) |
| `►` [Overview](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-overview) |
| `► ►` [Local Temperature](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-local-temperature) |
| `► ►` [Date](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-date) |
| `► ►` [Time](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-time) |
| `► ►` [Week Day](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-week-day) |
| `► ►` [Weather](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-weather) |
| `► ►` [Moon Phase](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-moon-phase) |
| `► ►` [Min Max Temperature](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-min-max-temperature) |


# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Forecast
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Overview
The forecast overlay has several dynamic elements to the UI lets take a in depth look at how these things work.  
  
By default when the player holds down the END key on their keyboard the overlay will show. When the key is released the overlay will hide automatically.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Local Temperature
The local temperature for the player can be found above the columns.  
  
This temperature updates based on the players temperature format and can be C or F formatted.  
  
The local temperature accounts for all localized temperature including temperature adjustments from heaters and coolers.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Date
On the same text line after the local temperature there is the computer date.  
  
This is the current date of the computer running the game, though this value can be shifted based on the time offset game rule.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Time
On the same text line after the date there is the game time.  
  
This is the current time of the computer running the game, though this value can be shifted based on the time offset game rule.  
  
The time format is also customizable for each player through the format command.  
  
It can be a 24 hour format or a 12 hour format. By default it's 12 hour.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Week Day
The text on the top of the columns is sprites that are translated for each supported language that lists the day of the week.  
  
The current day is on the left side and will progress into the future the further right you go.  

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Weather
Below the day of the week there are weather icons.  
  
Weather is automatically calculated for the 7 days and will shift forward in time at midnight.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Moon Phase
Below the weather icon is the moon phase icon, this shows what moon phase for the 7 day forecast.  
  
Like the weather it is automatically calculated when the date updates or the game rule for the moon phase duration changes.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Min Max Temperature
Below the moon phase there is the minimum and maximum temperature values for that day.  
  
This does not show the current temperature but rather the highest temperature and the lowest temperature for that day.