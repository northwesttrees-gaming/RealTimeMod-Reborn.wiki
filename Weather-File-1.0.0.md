> [!NOTE]
> This page is updated to mod version 1.1.0.

# 💬 Overview
This file was added in release 1.1.0.  
  
This config file controls the weather in the game and is used in some other features for the mod such as the 7-day forecast.


# 📁 File Example
```json
{
  "weather": {
    "1": {
      "weather_name_prefixes": {
        "1": ""
      },
      "weather_name": "Sunny",
      "weather_command": "weather clear 1d",
      "icon": "minecraft:clear",
      "min_range": 1,
      "max_range": 63
    },
    "2": {
      "weather_name_prefixes": {
        "1": "Light ",
        "2": "Moderate ",
        "3": "Heavy "
      },
      "weather_name": "Rain",
      "weather_command": "weather rain 1d",
      "icon": "minecraft:rain",
      "min_range": 64,
      "max_range": 84
    },
    "3": {
      "weather_name_prefixes": {
        "1": "Thunder ",
        "2": "Electric "
      },
      "weather_name": "Storm",
      "weather_command": "weather thunder 1d",
      "icon": "minecraft:thunder",
      "min_range": 85,
      "max_range": 100
    }
  },
  "day1": {
    "weather_name": "Sunny",
    "weather_command": "weather clear 1d",
    "icon": "minecraft:clear",
    "day": 27.0,
    "month": 4.0,
    "year": 2024.0
  },
  "day2": {
    "weather_name": "Sunny",
    "weather_command": "weather clear 1d",
    "icon": "minecraft:clear",
    "day": 27.0,
    "month": 4.0,
    "year": 2024.0
  },
  "day3": {
    "weather_name": "Light Rain",
    "weather_command": "weather rain 1d",
    "icon": "minecraft:rain",
    "day": 28.0,
    "month": 4.0,
    "year": 2024.0
  },
  "day4": {
    "weather_name": "Sunny",
    "weather_command": "weather clear 1d",
    "icon": "minecraft:clear",
    "day": 29.0,
    "month": 4.0,
    "year": 2024.0
  },
  "day5": {
    "weather_name": "Sunny",
    "weather_command": "weather clear 1d",
    "icon": "minecraft:clear",
    "day": 30.0,
    "month": 4.0,
    "year": 2024.0
  },
  "day6": {
    "weather_name": "Thunder Storm",
    "weather_command": "weather thunder 1d",
    "icon": "minecraft:thunder",
    "day": 31.0,
    "month": 4.0,
    "year": 2024.0
  },
  "day7": {
    "weather_name": "Heavy Rain",
    "weather_command": "weather rain 1d",
    "icon": "minecraft:rain",
    "day": 1.0,
    "month": 5.0,
    "year": 2024.0
  }
}
```
# 📝 Settings
## Weather Object
- The weather object is the main object where the mod looks for weather settings.
- Other mods and mod packs can expand this list to add custom weather support.
- Inside the "weather" object is group IDs starting at 1 and counting up for each weather type.
- The default weather is already given group IDs between 1 and 3 though these numbers can be changed.
### Weather Group
- The weather group objects nest under the 'weather' object
- There is no limit to the highest number you can assign though the minimum number needs to be 1.
- The IDs must also not skip numbers and must increase for each entry for example 1, 2, 3, 4, 5
- Don't set ids like 1, 2, 3, 6, 7 as this will break the reading system.
- IDs must also not repeat for example 1, 2, 3, 3, 4 as this will also break the reading system.
### Weather Name Prefixes
- Weather name prefixes are words that are randomly chosen from the list when the weather is generated for the days.
- It is required to have at least one prefix though the string can be left blank by using "" if you don't want prefixes.
- You can add an empty space at the end to make a two-word prefix like "Heavy " which will display as "Heavy Rain".
- Not adding a space at the end will make the string one long string like "HeavyRain".
### Weather Name Prefix Object
- The weather group objects nest under the 'weather_name_prefixes' object
- There is no limit to the highest number you can assign though the minimum number needs to be 1.
- The IDs must also not skip or repeat numbers and must increase for each entry for example 1, 2, 3, 4, 5
- Don't set IDs like 1, 2, 3, 6, 7 as this will break the reading system.
- IDs must also not repeat for example 1, 2, 3, 3, 4 as this will also break the reading system.
### Weather Name
- The weather name is required and is used in the name of the weather.
- It is important to name it something resilient to the weather as it will be used in the 7-day forecast.
- Some examples of the names can be seen in the config file example above.
### Weather Command
- The weather command is the command that should run to change the weather.
- Other mods that have commands to set the weather can be used in this command line.
- You don't need the slash '/' for the command, and it is advised to leave it out.
### Icon
- This is the id I have assigned the icons I have made and added support for.
- The icons can be found on [this page](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather-File-Icons) with their icon strings.
### Min/Max Range
- Controls the probability of the weather generating.
- The minimum range is a value of 1.
- The maximum range is a value of 100.
- Keep in mind that this is not a % chance but a set range for a random number to trigger the weather.
- In the example above the ranges are from 1-63 for clear, 64-84 for rain, and 85-100 for thunder.
- When the weather day is generated and the random number lands between 85 and 100 (15% chance) then it will be thundering that day.
- When the weather day is generated and the random number lands between 64 and 84 (20% chance) then it will be raining that day.
- When the weather day is generated and the random number lands between 1 and 63 (65% chance) then it will be clear that day.
## Days Object
- The day object is the main object for the generated weather settings.
- These values will be replaced depending on the date of the host.
- If the last date is less than the host computer date then the mod will calculate if it's within the 7 days and shift the weather to that day.
- If the last date exceeds day7 date in the config file then all days are generated new values.
### Day Weather Name
- This is the display name for the weather.
- It combines a random Weather Name Prefix and the Weather Name for the weather.
- It is obtained when the weather is generated for this day.
### Day Weather Command
- This is the command that this day will run.
- It is obtained when the weather is generated for this day.
### Day
- This is the scheduled date for the day for the weather.
- The decimal point does not matter.
### Month
- This is the scheduled date for the month for the weather.
- The decimal point does not matter.
### Year
- This is the scheduled date for the year for the weather.
- The decimal point does not matter.

# Notes
## Force Regeneration
It is possible to run the /rtma set lastDate <day> <month> <year> back in time after setting the config file dates to an older date. For example, if the computer time is the 26th for day1 then setting the config file to the 25th for that day and updating all other days to count up then running the RTMA command will force the config file to shift the weather forward by one day and generate new weather on day7.

# 🔗 Related Pages
- [Mod Setting File](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Mod-Settings-File)
- [Game Setting File](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Settings-File)

# 📑 Changes
## v1.1.0
- Added the setting for 'weather'
- Added the setting for weather 'ids'
- Added the setting for weather 'icon'
- Added the setting for 'weather_name_prefixes'
- Added the setting for 'weather_name'
- Added the setting for 'weather_command'
- Added the setting for 'min_range'
- Added the setting for 'max_range'
- Added the setting for day# 'icon'
- Added the setting for 'day1 - day7'
- Added the setting for 'day'
- Added the setting for 'month'
- Added the setting for 'year'