You can also use the "menu" command in discord to get the command list.

Attention! you should add the [prefix](https://github.com/ccchang123/Discord-Bot/wiki/config#command-prefix) before the command.

# User command
### menu
> Open the command menu.
### gay
> Get someone's gay level.
>
> _Just fun_
### time
> Get the current time.
# Admin command
## Bot management
### chlang
> Change the bot language.
>
> _When restart the bot, the language setting will follow the config.json_
### chact
> Change the bot activity.
>
> _When restart the bot, the activity setting will follow the config.json_
### exit
> End the bot.
>
> _Only the [server owner](https://github.com/ccchang123/Discord-Bot/wiki/config#owner-id) can use this command._
### reload
> Reload the config and language file.
## Server management
### addadmin
> Add a member to the administrator list
>
> Members can use admin command when ther are in the administrator list.
>
> If you have the administrator permission in discord, you also can use admin command.
>
> _Only the server administrator can use this command._
### addbypass
> Add a member to the bypass list
>
> Members will not be warned, muted, kicked, banned when they are in the bypass list
>
> _Only the server administrator can use this command._
### ban
> Ban a user.
### clear
> Clear the message.
>
> You can also mention a user for delete.
### copy
> Copy the current channel.
>
> You can add "-d" in command to **copy and delete** the current channel.
### clearwarn
> Clear member's warning.
>
> You can add "-a" to the end of the command to clear **all warnings**.
### kick
> Kick a member.
### mute
> Mute a member.
### removeadmin
> Remove a member from the administrator list.
>
> _Only the server administrator can use this command._
### removebypass
> Remove a member from the bypass list.
>
> _Only the server administrator can use this command._
### showwarn
> Show the number of warnings for members.
### tlm
> Send the Time-limited message.
>
> Messages will be deleted after 10 minutes.
### unban
> Unban a user.
### unmute
> Unmute a member.
### warn
> Warn a member.
### uinfo
> Show a member's information.
## Dangerous command
### RESET
> Clear **everything** in config.json and warns.json, and set to initial setting.
>
> _Only the [server owner](https://github.com/ccchang123/Discord-Bot/wiki/config#owner-id) can use this command, and debug mode must be enabled._
>
> After you reset the bot, please setup the config and restart the bot.
## Music bot command
### play (p)
> Play the music from url.
### pause
> Pause the music.
### resume
> Resume the music.
### repeat
> Switch the repeat mode.
### volume
> Change the volume of bot.
### stop
> Stop the music
### connect
> Let the bot connect to your channel.
### leave
> Let the bot leave from your channel.