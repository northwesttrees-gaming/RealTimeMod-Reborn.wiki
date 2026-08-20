> [!NOTE]
> This page reflects the latest version of Real Time Mod ``2.9.0`` and up.

# Page Index
| [Back to Real Time Mod 2 Blocks Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Blocks) |
| --- |

| Sections |
| --- |
| [Overview](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-overview) |
| `►` [Events](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-events) |
| `►` [Calendar Numbers](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-calendar-numbers) |
| `►` [Usage](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-usage) |
| `►►` [Active Days](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-active-days) |
| `►►` [Days Since Creation](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-days-since-creation) |
| `►►` [Anniversary](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-anniversary) |
| [History](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-history) |

# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#page-index) Overview
| [Back to Real Time Mod 2 Blocks Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Blocks) |
| --- |

The Calendar Block is placed using the [Calendar item](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Item:-Calendar).  
  
When the block is broken, it will drop the Calendar item, allowing it to be collected and placed again.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#page-index) Events
The Calendar Block uses special border textures to indicate when an IRL event is taking place. Only events with static calendar dates are supported.  
  
The currently supported events are listed below.

| Date | Note | Colors |
| --- | --- | --- |
| Feb 14 | Valentine's Day | Red, Pink |
| Mar 17 | Saint Patrick's Day | Green, Gold |
| Oct 31 | Halloween | Black, Orange |
| Dec 25 | Christmas | Red, Green |

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#page-index) Calendar Numbers
The block uses random ticks to update the current day number whenever a random tick occurs.  
  
Random ticking also provides support for blocks generated as part of structures, as these blocks need to receive a random tick before they can begin their post-generation ticking behavior.

## [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#page-index) Usage
Right-clicking with the Calendar will display additional information about the world:  
  
1. Active Days – The number of real-world (IRL) days the world has been active.
2. Days Since Creation – The number of real-world (IRL) days that have passed since the world's recorded creation date.
3. Anniversary – The month, day, and year of the world's recorded creation date.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#page-index) Active Days
Active days is a counter for how many days the game has been active for.  
  
In single player, this counter tracks how many different real-world (IRL) days the player has logged into the world.  
  
For example, the counter will be 1 on the day the world is created. If the player logs into the world on a different IRL day, such as the following day, the counter will increase to 2.  
  
In multiplayer, this counter tracks the number of real-world (IRL) days the server has been active.  
  
Unlike single player, the counter will continue to increase as long as the server is running and the world tick update script can execute. If the server or game is paused in a way that prevents the world tick update script from running, the counter will not progress.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#page-index) Days Since Creation
This number represents how many real-world (IRL) days have passed since the world was created.  
  
For example, if the world was created on August 10, 2026, and you log in again on August 17, 2026, the number will return 7, as seven days have passed since the world's creation date.  
  
This calculation works the same way in both single player and multiplayer.

### [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#page-index) Anniversary
This date represents when the mod was first added to the world. If the mod was added on the same day the world was created, this date will also represent the anniversary of the world's creation.

> [!NOTE]
> Do note that the creation date is always when the mod is added to the game.  
>  
> If the mod is added after it was created the date will be when the mod was added not the actual day the game was created.
# [▲](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#page-index) History
| [Back to Real Time Mod 2 Blocks Wiki](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Blocks) |
| --- |

- `2.9.0`
  - Added the Calendar block.
  - Added calendar block right-click event.
  - Added calendar block tick update event.
  - Added random tick support.
  - Added 31 day textures for the block.
  - Added 4 event day textures for the block.
  - Added support for being placed from the Calendar item.