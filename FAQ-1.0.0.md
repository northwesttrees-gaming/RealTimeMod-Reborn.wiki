# General FAQ
### ❓ Is it a server-only mod?
- No, it requires both clients and servers to have the same version of the mod installed.
### ❓ Can I use this mod in a mod pack?
- Yep this is fine, I just ask that you provide a link to the CurseForge mod page or GitHub Repository to direct some traffic back to the mod.
### ❓ Will you update the Forge version of this mod?
- No, it would require me to keep the mod on 1.20.1 which limits the reach of the Minecraft community and is also more work to maintain both versions.
### ❓ Will you support NeoForged 1.XX.X?
- Whatever version MCreator ports to I will port the mod to. 
- I will not backport to older versions unless the latest generator for MCreator supports that version.
### ❓ Will you release the source code?
- I rarely release source code for my mods, so it is unlikely for me to release it for RTM.
### ❓ Is this mod based on any existing mod?
- This mod was not influenced by any existing mods.
- The original mod I made was for Minecraft Forge,  
  but I decided to remake it for the NeoForge mod loader.

# Time FAQ
### ❓ The time is not correct!
- If you're hosting a server the time is according to the server time not player time.
- Running the mod from a LAN server will be the LAN host's time, not the player's time.
- Running the mod in single-player will be your own computer time.
### ❓ I uninstalled the mod but the time does not update why?
- You will need to reenable the game rule ``/gamerule doDaylightCycle true`` then time will work again.
### ❓ How can I get the time in-game?
- You can use ``/rtm time get`` which will get the time of day in a 12-hour format.
### ❓ How does the mod keep the time still?
- The mod disabled the game rule ``doDaylightCycle`` which controls the time progression.
### ❓ How does Minecraft calculate time?
- Minecraft time is 6 hours ahead.
- A day consists of 24000 ticks or 1000 ticks per hour or 16.66 ticks per minute.
### ❓ How does the mod calculate time?
- The mod gets the computer time which is in 24h format then converts the time to ticks.
- The ticks mentioned above are 1000 ticks per hour.
- Minutes are also calculated 1/4 of the 1000 ticks which is 250 ticks for 15 minutes.
- Once the hour and minutes are calculated they are added to a final time.
- The mod then sets the time every 15 minutes which moves the sun and moon ever so slightly.

# Weather FAQ
### ❓ Is it possible to make a similar system but for the weather?
- This has been added in ``1.1.0`` for this version of the mod.
### ❓ How can I check the weather?
- All players can use the ``/rta weather`` command to open the interactive GUI for the seven-day forecast.
### ❓ I uninstalled the mod but the weather does not update why?
- You will need to reenable the game rule ``/gamerule doWeatherCycle true`` then weather will work again.
### ❓ Is it possible to get the actual weather?
- Sadly no. There is not a way to make this happen. And even if it was possible IRL weather is too unpredictable.
### ❓ Is it possible to add custom weather?
- Yep! The weather.json file supports any mod that can trigger weather using commands.
- The top part of the document under the ``weather`` object controls the weather generation for the forecast below that object.
### ❓ Is it possible to add custom icon support for a mod?
- Due to how Minecraft is set up and what MCreator offers there is no way I can do this without adding official support.
- However, if the mod has lots of downloads I can work towards adding support officially, in this case, open a feature request on the issue tab.

# Moon Phase FAQ
### ❓ The moon phase does not change why?
- This is because of the way the time is currently calculated.
- For proper support for moon phases I need to calculate IRL moon cycles and then apply this to each month in-game.
- However, this will be added soon though 1.0.0 and 1.1.0 don't have support for it.
- ``1.2.0`` will bring moon cycles to the mod.
### ❓ The full moon IRL and mod full moon don't match why?
- The moon phases IRL are not on exact days. Many conditions can alter the actual real phase of our moon.
- The mod instead calculates the moon stage based on the number of days that month and decides it by the 8 phases.
- This gives a bit more accuracy.
- If it was done based on real time it would require recalibration ever so often which if not done would make the feature break.
### ❓ Will there be support for the northern and southern hemispheres?
- Yes, I can add support for this and plan to do so. 
- There will be a new setting in the game_settings.json file that can toggle which version.
- But this will only affect the forecast page, not the actual game's moon texture.
### ❓ What is the average day length for each moon phase?
- The phases are pre-calculated based on how many days the month has.
- For months with 31 days, 7 phases are 4 days, and the last phase is 3 days.
- For months with 30 days, 6 phases are 4 days, and the last 2 phases are 3 days.
- For February with 29 days (Leap year), 5 phases are 4 days, and the last 3 phases are 3 days
- For February with 28 days, 4 phases are 4 days, and the last 4 phases are 3 days.

# Feature FAQ
### ❓ Will this version get the calendar like the forge version?
- Yep, this is on my to-do list I will be remaking the calendar and adding better customization support.
### ❓ Will you make a 24-hour format?
- ``1.2.0`` will bring this feature.
### ❓ Will you add support for Serene Seasons?
- Yes, This was already added to the mod in the upcoming release for 1.2.0.