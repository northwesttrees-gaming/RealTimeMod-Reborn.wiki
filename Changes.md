# Upcoming
### ADDED
- Added support for the northern and southern hemispheres
- Added support for moon phases was added to the weather forecast page GUI.
- Added support for Serene Seasons check the wiki page for Serene Seasons for more information.
- Added six advancements related to the mod.
- Added support for the /rtm time command to get a 24h format and 12h format.
- Added support to offset the real-time hours and minutes in the game settings.
### CHANGES
- The game_settings.json file now supports hemisphere to change the direction the moon phases render in.
- Real Time now is influenced by moon time which sets the time based on the first week in the game, so you can see the details below.
- Changed the icons for the moons for the weather forecast pages.
- The get parameter in the rtm time command has been changed to a string to support both 12 and 24 formats.
- game_setting.json file now supports real_time_hour_offset and real_time_minute_offset.
### FIXES
- Fixed display time for the date on the weather page.
- Fixed moon phase not changing from full moon.
### NOTES
- The hemisphere affects the direction in which the moon phase goes.
- Moon time is influenced by the day of the month and how many days are in the set month.
- The rtm time get command is now rtm time format.
- The rtm time format can be 12 or 24.
- The real_time_hour_offset ranges between -24 and 24.
- The real_time_minute_offset ranges between -60 and 60.
- The moon phase does not change when offsetting the real-time, this is because of the weather forecast.

# RTM 1.1.0 | NeoForge 1.20.4
### ADDED
- Added the weather.json that controls default weather and adds support for mods that add custom weather via commands.
- Added weather forecast generation for the next 7 days.
- Added global map variables to keep track of the last played date for the date checker script.
- Added date checker function which is run through the Minecraft function tick tag.
- Added a new command to run the script for the date checker under /rtma run dateChecker.
- Added more command messages to support the new commands added.
- Added support to disable time being set to real-time in the game-settings.json file.
- Added support for weather generation after the weather has been moved towards 'day1'.
- Added support to the weather.json to have custom weather names and weather name prefixes. Eg Heavy Rain or Moderate Rain etc.
- Added the date checker script which keeps track of the last time day/month/year the game was played and runs script dependent on dates.
- Added support for the weather to change based on the date changing, new weather will be moved forward to 'day1' in the weather.json file.
- Added support to check the last played date for debugging purposes. This can be run using the new /rtma get lastDate command.
- Added GUI for seven-day forecast and per day weather page with additional information.
- Added weather icons for Minecraft clear, rain, and thunder weather.
- Added moon icons for moon phases which will be coming in a future version.
- Added a new command for '/rtm weather' which opens the seven-day forecast GUI.
- Added weather.json value called icon in both the weather object and day# objects to allow support for GUI icon detection.
### CHANGES
- The game_settings.json file now supports do_weather_cycle to change the doWeatherCycle game rule.
- The game_settings.json file will automatically update for older versions of the file when a world is loaded.
- The game_settings.json file now supports do_real_time and do_forecast which enables or disables weather and real-time mechanics.
### NOTES
- Custom weather icons can be requested but will require me to manually make and add them to the UI.

# RTM 1.0.0 | NeoForge 1.20.4
### ADDED
- Added the RTM TIME GET public command to get the time of day.
- Added the RTMA RUN TIME script command which requires op permission level 2.
- Added script to convert computer time to game time.
- Added function to run the RTMA RUN TIME command.
- Added the mod-settings.json to control the game settings file location.
- Added the game-settings.json to control settings for the mod.
- Added support to have per-world game settings and support for the server and single-player folder directories.
- Added setting in the game-settings.json to disable the override for the doDaylightCycle setting.
- Added script to get the values from the config files.