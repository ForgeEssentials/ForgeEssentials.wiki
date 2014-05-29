**CONFIGURATION**
The configuration file for this can be found in `./ForgeEssentials/Chat/config.cfg`
For the chat formatting, codes are provided in the config file. 

_**Group chat prefixes and suffixes**_
The group prefixes and suffixes however are slightly different than standard chat formatting. They require special codes in the format {ladderName<:>zoneName}. Because a player can be in multiple zones, at multiple times, this kind of format is used so that an Admin may retain the prefixes of his Admin group in the GLOBAL zone while still having fun in the server Arena zone as one in the Contender group. Don't forget that if you don't have many groups, you can still use {...<:>...} to display groups from any ladder (first "..."), and any zone (second "...").

_**Censoring**_
The chat configuration file contains a list of banned words. You can add and remove these words from that list to control what will be censored and what will not be censored in the chat windows. Censoring can also be removed entirely by setting the "censor" property to false.

**COMMANDS**

Command Usage|Aliases|Permission Node|Description
------|-------------|-----|------
`/msg [player,server,console,irc] <message>`|`/tell` or `/whisper`|`fe.chat.msg`|Sends a message directly to a player. Sends a private message.
`/r`||`fe.chat.r`|Replies to a message
`/nickname <nick>`|`/nick`|`fe.chat.nickname`|Changes the your own nickname
`/nickname del`|`/nick`|`fe.chat.nickname`|Removes your own nickname
`/nickname <playername> <nick>`|`/nick`|`fe.chat.nickname.others`|Changes another players nickname
`/nickname <playername> del`|`/nick`|`fe.chat.nickname.others`|Removes another players nickname
`/mute <playername>`||`fe.chat.mute`|Mutes a player
`/unmute <player>`||`fe.chat.unmute`|Unmutes a player
`/pm <player>`||`fe.chat.pm`|Enable persistent message for a player. Use /pm to turn off.
`/mail <playername> <message>`|`/femail`|`fe.chat.mail`|Sends a message to someone which can be read later.
`/automessage select <id>`|`/am`|`fe.chat.automessage`|Select a message as the next message to broadcast
`/automessage broadcast <id>`|`/am`|`fe.chat.automessage`|Broadcast a selected message
`/automessage add <message>`|`/am`|`fe.chat.automessage`|Add a message
`/automessage del <id>`|`/am`|`fe.chat.automessage`|Remove a message
`/irc <reconnect>`||`fe.chat.irc`| Connects the IRC bot to the configured IRC server.
`/irc <disconnect>`||`fe.chat.irc`| Disconnects the IRC bot to the configured IRC server.

**OTHER PERMISSIONS**  
`fe.chat.usecolor`  Controls if a & format tags will be replaced when the player chats.

**IRC INTERGTATION**  
The chat module now contains integrated support for IRC courtesy of luacs1998. If you know what IRC is... then this feature is largely self-explanatory. Settings for IRC may be found in the chat config. 