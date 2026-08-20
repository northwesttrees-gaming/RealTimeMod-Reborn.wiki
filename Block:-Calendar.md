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
| `►` [Temperature](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Block:-Calendar#-usage) |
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