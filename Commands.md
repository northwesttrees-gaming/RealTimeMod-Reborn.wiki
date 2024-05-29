The mod has some commands some are used for script so they can run in functions others are player based commands.
The two commands used in the mod are:
- ``/rtm`` the player based command which does not require op permission.
- ``/rtma`` is the admin permission command with some debugging tools and commands for the mod.

# 👍 RTM Command
The structure for the player command looks like below.
- ``/rtm`` This is the root command.
  - ``weather`` opens the weather GUI for the player running the command.
  - ``time`` the main command for time.
    - ``12`` prints out the time in a 12-hour format for the player.
    - ``24`` prints out the time in a 24-hour format for the player.

# 🔒 RTMA Command
The structure for the admin command looks like below.
- ``/rtma`` This is the root command.
  - ``get`` This gets mod script values!
    - ``lastDate`` Gets the last saved date from the DateChecker
  - ``run`` This runs mod script!
    - ``advancement`` This runs advancement script!
    - ``dateChecker`` This checks if the date has changed and runs script!
    - ``time`` This runs the time script for the mod!
    - ``weather`` This runs the weather script for the mod!
  - ``set`` This sets mod script values!
    - ``lastDate`` Sets the last date variables.
      - ``<day>`` The day that the last date should be set to.
        - ``<month>`` The month that the last date should be set to.
          - ``<year>`` The year that the last date should be set to.