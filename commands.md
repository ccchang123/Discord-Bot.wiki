You can also use the "menu" command in discord to get the command list.

Attention! you should add the [prefix](https://github.com/ccchang123/Discord-Bot/wiki/config#command-prefix) before the command.

> [someVariable] – required 
> 
> (someVariable) – optional

# User command
### menu (page)
> Open the command menu.
### gay [member]
> Get someone's gay level.
>
> _Just fun_
### time
> Get the current time.
### !prefix
> check the prefix of bot.
### !function
> check the function enable or disable.
### !info
> Check the informations of bot.
# Admin command
## Bot management
### chlang [language]
> Change the bot language.
### chact [activity]
> Change the bot activity.
>
> _When restart the bot, the activity setting will follow the config.json_
### exit
> End the bot.
>
> _Only the [bot owner](https://github.com/ccchang123/Discord-Bot/wiki/config#owner-id) can use this command._
### reload
> Reload the config and language file.

## Server management
### add [option] [content]
> Add the content to option.
> 
### addadmin [member]
> Add a member to the administrator list
>
> Members can use admin command when ther are in the administrator list.
>
> If you have the administrator permission in discord, you also can use admin command.
>
> _Only the server administrator can use this command._
### addbypass [member]
> Add a member to the bypass list
>
> Members will not be warned, muted, kicked, banned when they are in the bypass list
>
> _Only the server administrator can use this command._
### ban [member] (--sync) (reason)
> Ban a user.
### clear [count] (member)
> Clear the message.
>
> You can also mention a user for delete.
### copy (-d)
> Copy the current channel.
>
> You can add "-d" in command to **copy and delete** the current channel.
### clearwarn [member] (-a)
> Clear member's warning.
>
> You can add "-a" to the end of the command to clear **all warnings**.
### cd
> Delete the current channel.
### ci
> make current channel unavailable to other members.
### check [option]
> Check the option.
> 
### kick [member] (--sync) (reason)
> Kick a member.
### mute [member] (--sync) (reason)
> Mute a member.
### remove [option] [content]
> Remove the content from option.
> 
### removeadmin [member]
> Remove a member from the administrator list.
>
> _Only the server administrator can use this command._
### removebypass [member]
> Remove a member from the bypass list.
>
> _Only the server administrator can use this command._
### set [option] [content] (true/false)
> Set the server functions.
> 
### showwarn [member]
> Show the number of warnings for members.
### slowmode (second)
> set the slow mode delay for channel
### send [member] [message]
> Sending private messages to member with bot.
### tlm [second] [message]
> Send the Time-limited message.
>
> Messages will be deleted after 10 minutes.
### unban [member]
> Unban a user.
### unmute [member]
> Unmute a member.
### warn [member] (--sync) (reason)
> Warn a member.
### uinfo (member)
> Show a member's information.
## Dangerous command
### RESET
> Clear **everything** in config.json and warns.json, and set to initial setting.
>
> _Only the [bot owner](https://github.com/ccchang123/Discord-Bot/wiki/config#owner-id) can use this command, and debug mode must be enabled._
>
> After you reset the bot, please setup the config and restart the bot.
## Music bot command
### play / p [music url / music name]
> Play the music from url.
### pause
> Pause the music.
### resume
> Resume the music.
### repeat
> Switch the repeat mode.
### volume [volume(%)]
> Change the volume of bot.
### skip
> skip the music.
### stop
> Stop the music.
### leave
> Let the bot leave from your channel.
### playlist / pl
> Check the playlist.
### listmove [before number] [after number] 
> Move the playlist order.
### listremove [number]
> Remove the music from playlist.
### listrandom
> Shuffle playlist order.
### favorite add [music url]
> Add the music to your favorite list.
### favorite remove [music number / -a]
> Remove the music from your favorite list.
### favorite list
> Check your favorite list.
### favorite play [music number / -a]
> Play the music from your favorite list.
