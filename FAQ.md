# The time is not correct!
- If you're hosting a server the time is according to the server time not player time.
- Running the mod from a LAN server will be the LAN host's time, not the player's time.
- Running the mod in single-player will be your own computer time.
# Will you update the Forge version of this mod?
- No, it would require me to keep the mod on 1.20.1 which limits the reach of the Minecraft community and is also more work to maintain both versions.
# Will you support NeoForged 1.XX.X?
- Whatever version MCreator ports to I will port the mod to. 
- I will not backport to older versions unless the latest generator for MCreator supports that version.
# How does Minecraft calculate time?
- Minecraft time is 6 hours ahead.
- A day consists of 24000 ticks or 1000 ticks per hour or 16.66 ticks per minute.
# How does the mod keep the time still?
- The mod disabled the game rule ``doDaylightCycle`` which controls the time progression.
# How does the mod calculate time?
- The mod gets the computer time which is in 24h format then converts the time to ticks.
- The ticks mentioned above are 1000 ticks per hour.
- Minutes are also calculated 1/4 of the 1000 ticks which is 250 ticks for 15 minutes.
- Once the hour and minutes are calculated they are added to a final time.
- The mod then sets the time every 15 minutes which moves the sun and moon ever so slightly.
# Will this version get the calendar like the forge version?
- Yep, this is on my to-do list I will be remaking the calendar and adding better customization support.
# Is it possible to make a similar system but for the weather?
- For sure! This was actually on my to-do list for the forge version but I never got around to making the assets.
# Is it a server-only mod?
- No, it requires both clients and servers to have the same version of the mod installed.
# Will you release the source code?
- I rarely release source code for my personal mods, so it is unlikely for me to release it for RTM.
# How can I get the time in-game?
- You can use ``/rtm time get`` which will get the time of day in a 12-hour format.
# Will you make a 24-hour format?
- Maybe one day, though right now no.
# Can I use this mod in a mod pack?
- Yep this is fine, I just ask that you provide a link to the CurseForge mod page or GitHub Repository to direct some traffic back to the mod.
# Is this mod based on any existing mod?
- This mod was not influenced by any existing mods.
- The original mod I made was for Minecraft Forge,  
  but I decided to remake it for the NeoForge mod loader.
# I uninstalled the mod but the time does not update why?
- You will need to reenable the game rule ``/gamerule doDaylightCycle true`` then time will work again.