> [!NOTE]
> This page is updated to mod version 1.2.0.

# 💬 Overview
This file was added in release 1.0.0.  
  
This config file has some properties for the mod which the player can enable or disable by default.
This file can be generated in a few locations based on the mod-settings.json file read the page for the file for more information.

# 📁 File Example
```json
{
  "hemisphere": "northern",
  "do_daylight_cycle": false,
  "do_weather_cycle": false,
  "do_real_time": true,
  "do_forecast": true,
  "real_time_minute_offset": 0,
  "real_time_hour_offset": 0
}
```
# 📝 Settings
## Hemisphere
- This setting was added in RTM 1.2.0 for NeoForge.
- This setting controls seasons and moon phases which will be tuned to the IRL hemisphere conditions.
- This setting supports ``northern`` and ``southern`` values.
## Do Daylight Cycle
- This setting was added in RTM 1.0.0 for NeoForge.
- When set to false the mod will override the game rule ``doDaylightCycle`` and set the value based on the config value.
- The mod works best when this setting is set to ``false``. It looks smoother than running it as true.
## Do Weather Cycle
- This setting was added in RTM 1.1.0 for NeoForge.
- When set to false the mod will override the game rule ``doWeatherCycle`` and set the value based on the config value.
- To use forecasts it is required that the value is set to false.
## Do Real Time
- This setting was added in RTM 1.1.0 for NeoForge.
- When this is set to true the time will update based on the host's computer time.
## Do Forecast
- This setting was added in RTM 1.1.0 for NeoForge.
- When this is set to true the mod will control the game weather.
## Real Time Minute Offset
- This setting was added in RTM 1.2.0 for NeoForge.
- It can offset the time in minutes.
- Its range is between -60 and 60.
## Real Time Hour Offset
- This setting was added in RTM 1.2.0 for NeoForge.
- It can offset the time in minutes.
- Its range is between -24 and 24.

# 🔗 Related Pages
- [Mod Setting File](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Mod-Settings-File)
- [Weather File](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather-File)

# 📑 Changes
## v1.0.0
- Added the setting for 'do_daylight_cycle'
## v1.1.0
- Added the setting for 'do_weather_cycle'
- Added the setting for 'do_real_time'
- Added the setting for 'do_forecast'
## v1.2.0
- Added the settings for 'hemisphere', 'real_time_minute_offset', and 'real_time_hour_offset'.
- Added values for ``hemisphere`` called ``northern`` and ``southern``
- Forecast does not adjust if the offset is applied due to it not storing forecasts outside of what is being displayed.