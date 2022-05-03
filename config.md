# Bot options

### version
> The bot version
>
> Don't change it.
### language
> Set the bot language.
>
> You can also use ".chlang" command in discord to change it.
>
> Can use: zh-tw, en-us, zh-cn

### token
> Your discord bot token.

### command-prefix
> What's the prefix with commands you want.
>

### custom-activity
> What's the text do you want bot display in activity status.
>
> _If you don't set, it will display current time._
>
> for example:

"custom-activity": "Discord Bot"

![](https://cdn.discordapp.com/attachments/901082947732520980/964440089960796160/unknown.png?size=4096)
### owner-id
> What's the id of the server owner, usually is your id.
>
> If you want disable it, please set 0

### enter-private-voice-channel-id
> When a user joins this channel, the bot will create a temp voice channel.
>
> If you want disable it, please set 0

### private-voice-category-id
> In which category the bot will create the temp voice channel.
>
> If you want disable it, please set 0

### picture-only-channel-id
> When user type in this channel, bot will delete message.
>
> If you want disable it, please set 0

### auto-mute
> How many warnings are there for members to automatically mute.
>
> If you want disable it, please do NOT set.
### auto-kick
> How many warnings are there for members to automatically kick.
>
> If you want disable it, please do NOT set.

### auto-ban
> How many warnings are there for members to automatically ban.
>
> If you want disable it, please do NOT set.

# Chat filter option

### chat-filter
> Enable chat filter?
> 
> Can use: true, false
>
> **_If you enable the chat-filter, please edit the chatfilter.txt file._**
>
> **_And make sure use the Regular Expression(regex) system._**

### chat-filter-action
> Action when member trigger the chat-filter
> 
> Can use: none, warn, mute, kick, ban

# Debug option

### debug-mode
> Enable debug mode?
> 
> _**It is recommended not to enable. Unless you need to use it.**_
> 
> _**If set true, bot will logging discord server everything.**_
> 
> _**and will create a BotLog.txt file in folder.**_
> 
> Can use: true, false

# Command options

### command-[command]
> Enable [command] command?
>
> Can use: true, false

### music-bot
> Enable music bot command?
>
> Can use: true, false