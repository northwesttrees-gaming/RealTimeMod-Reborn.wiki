> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.7.0`` and up.

# Page Index
| [Back to Real Time Mod 2 Blocks Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Blocks) |
| --- |

| Sections |
| --- |
| [Overview](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#-overview) |
| [Crafting](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#-crafting) |
| [Usage](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#-usage) |
| `►` [Active Days](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#active-days) |
| `►►` [Single Player](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#single-player) |
| `►►` [Multiplayer](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#multiplayer) |
| `►` [Days Since Creation](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#days-since-creation) |
| [History](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#-history) |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#page-index) Overview
| [Back to Real Time Mod 2 Blocks Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Blocks) |
| --- |

The Calendar item can be used to view the number of real-world (IRL) days that have passed since the world was created.  
  
The Calendar also displays the number of active days, representing how many days the world has been actively played.  

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#page-index) Crafting
![Crafting Recipe](https://raw.githubusercontent.com/northwesttrees-gaming/RealTimeMod-Reborn/refs/heads/main/wiki/recipes/crafting/calendar_crafting_recipe.png)

| Resource | Amount | Tag |
| --- | --- | --- |
| Light Blue Dye | 2 | c:dyes/light_blue |
| Paper | 2 | c:papers |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#page-index) Usage
Right click with the item to get the active days count and days since creation.  

## Active Days
Active days is a counter for how many days the game has been active for. 

### Single Player
In single player, this counter tracks how many different real-world (IRL) days the player has logged into the world.  
  
For example, the counter will be 1 on the day the world is created. If the player logs into the world on a different IRL day, such as the following day, the counter will increase to 2.

### Multiplayer
In multiplayer, this counter tracks the number of real-world (IRL) days the server has been active.  
  
Unlike single player, the counter will continue to increase as long as the server is running and the world tick update script can execute. If the server or game is paused in a way that prevents the world tick update script from running, the counter will not progress.

## Days Since Creation
This number represents how many real-world (IRL) days have passed since the world was created.  
  
For example, if the world was created on August 10, 2026, and you log in again on August 17, 2026, the number will return 7, as seven days have passed since the world's creation date.  
  
This calculation works the same way in both single player and multiplayer.

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar#page-index) History
| [Back to Real Time Mod 2 Blocks Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Blocks) |
| --- |

- `2.7.0`
  - Added calendar item.
  - Added crafting recipe for calendar item
  - Added item right-click mechanics for getting the variables.