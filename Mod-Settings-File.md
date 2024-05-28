> [!NOTE]
> This page is updated to mod version 1.2.0.

# 💬 Overview
This file was added in release 1.0.0.  
  
This file controls the location where the game config files should be generated.
You can enable use_world_folder by setting this to true to generate the game config files in each world.
If this is set to false then the default location for the server/client config will be used in either the root directory for the server or the root profile directory for the client.

If you are running the mod as a server then make sure to enable is_server to select the proper world folder configuration.
You can find even more details below about these two settings.

# 📁 File Example
```json
{
  "is_server": false,
  "use_world_folder": false
}
```
# 📝 Settings
## Is Server
- This setting can be ``true`` or ``false``.
- This setting is used to get the world folder path. Server and Client paths are structured differently.
- If you're running the game from a server set this value to ``true``.
- If you're playing on LAN or Single-player then you will want to set this value to ``false``.
- Server/LAN players connecting to the game does not need to set this value.
## Use World Folder
- This setting can be ``true`` or ``false``.
- This value will enable/disable per world game settings.
  
**Path when false:**
- For Single-player/LAN: ``..\%profile%\config\realtimemod``
- For Servers: ``..\%server-root-folder%\config\realtimemod``

**Path when true:**
- For Single-player/LAN: ``..\%profile%\saves\%world-folder%\config\realtimemod``
- For Servers: ``..\%server-root-folder%\%world-folder%\config\realtimemod``

# 🔗 Related Pages
- [Game Setting File](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Game-Settings-File)
- [Weather File](https://github.com/northwesttrees-gaming/RealTimeMod-Reborn/wiki/Weather-File)

# 📑 Changes
## v1.0.0
- Added the setting for 'is_server'
- Added the setting for 'use_world_folder'