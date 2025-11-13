> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.1.0`` and up.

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
| [Fortitude Stats](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-fortitude-stats) |
| `►` [Overview](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-overview-1) |
| `► ►` [Armor](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-armor) |
| `► ►` [Enchantment](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-enchantment) |
| `► ►` [Potion](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-potion) |
| `► ►` [Safe Temperature](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-safe-temperature) |
| [History](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#-history) |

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

## Weather Icons
Biomes can be tagged to give them specific weather icons. Below are the full list of valid tags.
| Icon set | Tag | Version |
| --- | --- | --- |
| Dry | real_time_mod:dry_biome_forecast |  2.0.0 and up |
| End | real_time_mod:end_biome_forecast | 2.1.0 and up |
| Nether | real_time_mod:nether_biome_forecast | 2.1.0 and up |
| Snowy | real_time_mod:wet_biome_forecast | 2.1.0 and up |
| Wet | real_time_mod:wet_biome_forecast | 2.0.0 and up |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Fortitude Stats
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Overview
The fortitude stats overlay has useful information about fortitude and how it effects the players safe temperature range.  
  
By default pressing and holding the HOME key will display the overlay. Releasing the key will hide the overlay.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Armor
The top stats has a chestplate icon this indicates the min (down arrow) and max (up arrow) of the armor's fortitude values.  
  
Other mods can add their armor to 5 real time mod tags to add support for their mods to make use of this system. By default the armor will have a default value of 0.
  
You can find the [armor type fortitude](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-armor-type-fortitude) on the attributes wiki page.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Enchantment
The next fortitude icon is a book, and displays the min (down arrow) and max (up arrow) of enchantment fortitude for all armor slots.  
  
Like armor types these values impact the safe temperature range for the player when the armor is being worn.  
  
You can find the [enchantment fortitude](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-enchantments-fortitude) on the attributes wiki page.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Potion
The next and final fortitude indicator is related to potions which can be seen by the glass bottle icon, like the other two it too has a min (down arrow) and max (up arrow) for fortitude.  
  
When the player has the fortitude potion effect for either high or low temperature it will display it's fortitude stats on this bar.  
  
You can find the [potion fortitude](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Attributes#-potion-fortitude) on the attributes wiki page.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) Safe Temperature
The last icon is a equal sign and indicates the final value of the safe temperature for the player when taking into account the fortitude values listed on the three slots above.  
  
The down arrow indicates the lowest safe cold temperature and the up arrow indicates the highest safe hot temperature.  
  
The temperature is calculated in the players preferred format unlike the point for the fortitude values being in Celsius.

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Overlays#page-index) History
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

- `2.0.0`
  - Added the forecast and fortitude stats overlay.
- `2.1.0`
  - Added biome tags for end, nether, and snowy for forecast weather icons.
