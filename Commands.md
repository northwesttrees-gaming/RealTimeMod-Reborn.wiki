> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.0.0`` and up.

# Page Index
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

| Sections |
| --- |
| [Commands](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#-commands) |
| `►` [Format](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#-format) |
| `► ►` [Command Structure](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#-command-structure) |
| `►` [Real Time Mod](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#-real-time-mod) |
| `► ►` [Command Structure](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#-command-structure-1) |
| `►` [Real Time Mod](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#-rtm-stats) |
| `► ►` [Command Structure](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#-command-structure-2) |
| [History](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#-history) |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#page-index) Commands
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#page-index) Format
The format command allows players to configure their experience for things like temperature and time formats.  
  
Its also possible to set if the player wants advanced weather icons.

| Command | Description |
| --- | --- |
| time | Sets the time format for yourself |
| temperature | Sets the temperature format for yourself |
| weather | Sets the weather icon format for yourself |

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#page-index) Command Structure
- format
  - time
    - use12Hour
    - use24Hour
  - temperature
    - useCelsius
    - useFahrenheit
  - weather
    - useAdvancedIcons
    - useBasicIcons

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#page-index) Real Time Mod
The realtimemod command is used for mod mechanics and mod creator support. 

| Command | Description |
| --- | --- |
| creation | Sets the worlds creation date |
| temperature update | Forces the block, player or entity to update it's temperature |
| temperature add | Adjusts the block, player or entities temperature using Celsius degrees |

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#page-index) Command Structure
- realtimemod
  - set
    - creation
      - year (min: 0)
        - month (min: 0, max: 11)
          - day (min: 1, max: 31)
            - hour (min: 0, max: 23)
              - minute (min: 0, max: 59)
                - second (min: 0, max: 59)
  - temperature
    - update
      - block
        - targetX (Block X position)
          - targetY (Block Y position)
            - targetZ (Block Z position)
      - entity
        - target (Single entity UUID)
      - player
        - target (Single player)
    - add
      - block
        - targetX (Block X position)
          - targetY (Block Y position)
            - targetZ (Block Z position)
              - amountC (The amount to add for temperature can be negative or positive numbers)
      - entity
        - target (Single entity UUID)
          - amountC (The amount to add for temperature can be negative or positive numbers)
      - player
        - target (Single player)
          - amountC (The amount to add for temperature can be negative or positive numbers)




## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#page-index) RTM Stats
The stats command lists stats about the game and it's players.  
  
Players must be online to check there stats.

| Command | Description |
| --- | --- |
| gameTime | This lists the full time the map has been running for. |
| playTime | This shows how long your player has been playing for. |

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#page-index) Command Structure
- rtmstats
  - gameTime
  - playTime
    - <player>

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Commands#page-index) History
| [Back to Real Time Mod 2 Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki) |
| --- |
- `2.0.0`
  - Added the format command
  - Added the ability for players to format their weather icons, temperature, and time formats.
  - Added the real time mod command.
  - Added a way for the mod to update players temperature
  - Added a way for the mod to add a value positive or negative to the players temperature.
- `2.4.0`
  - Added the RTM Stats command.
  - Added playTime which lists the amount of time the player has played for the stats command.
  - Added gameTime which lists the amount of time the game has run for for the stats command.