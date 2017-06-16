# Hey there! So you played on Bukkit server?
## This is what you need to know when playing on a ForgeEssentials powered server!


You know all of all the fun mini-games you played on those massive servers which you connected to with just plain vanilla Minecraft. And then you got invited to join a smaller server. A modded server. Maybe you already are familiar with mods like Optifine or Not Enough Items which you made your stay on Bukkit servers a bit more nicer.

Behold! The Forge Minecraft servers provide thousands of new blocks, new magic, new technology, new horizons!

_“But why doesn’t /sethome work as I always used it?”_

Because FE (ForgeEssentials) is not a clone of Bukkit Essentials. FE however provides a lot of common functionality. So let’s dive in those fancy commands you can use on a FE powered server!

### Rules
Before going any further, this must be done. No one likes rules but remember you are a guest on the server. So be sure you read the rules! On the chat you type in **/rules** and press enter.

All of the sudden a list of commandments appear.

    Obey the admins
    Do not grief

Well, not so bad after all isn’t it?
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/rules</td>
  <td>Displays a list of rules set by the server admins.</td>
</tr>
</table>

### Set Home
So after getting the rules of the server, we can go back to your question. You used to use “/sethome” on Bukkit. That’s great, and easy. You even could set multiple homes with that command. FE does provide you to set only ONE single home.

On the chat line you type **/home here** and all of the sudden you have a home to teleport to. It’s up to you build that home around this position though.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/home here<br>
      /fehome here</td>
  <td>Set’s your home to your current position.</td>
</tr><tr>
  <td>/home<br>
      /fehome</td>
  <td>Warps you to your home unless you haven’t set your home yet.</td>
</tr>
</table>

### Personal Warps
But in addition FE gives you Personal Warps! That’s right! Your own personal list of warps you can use as replacement of all those homes on Bukkit. Sounds logical. People usually prefer one place to call it home.

_“So how do these Personal Warps work?”_

If you want to instantly be able to warp to your farm then just head over to your farm first. Choose a nice position where you want to warp to. Found one? Now enter **/pwarp set farm** and you have set your first Personal Warp point! To warp to your farm just type **/pwarp farm** and you will be warped there the same way as with **/home**.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/pwarp set <i>name</i></td>
  <td>Set’s a personal warp point to your current position with the <i>name</i>.</td>
</tr><tr>
  <td>/pwarp <i>name</i></td>
  <td>Warps you to wherever <i>name</i> is.</td>
</tr><tr>
  <td>/pwarp list</td>
  <td>Shows you a list of all the Personal Warps you have set.</td>
</tr>
</table>

### Warp back to wherever
If the server admins allow you this, you are in luck! Mostly when you died at some dark random mine with lots of gold ore and diamonds in your inventory. To easily return to that forsaken place hit **/back** on the chat line. And within a blink or two of eye you stand next to the spot you died and reclaim your lost stuff.

Also very useful to just return to your last teleport location.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/back</td>
  <td>Teleport you to your last death or teleport location.</td>
</tr>
</table>

### Skip the night, sleep it through
Sundown is near. It’s getting darker and you’re far away from your bed and you haven’t brought one with you. Not enough armor to survive the long way home and you’re eager to continue your venture. So how safely get back here without all the hostile mobs that spawn at night? Warp yourself to your **/bed**! By default if 50% of all online players are sleeping, the night is skipped! Then hit **/back** again and there you are. A bright sunshiny day to continue right where you were!
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/bed</td>
  <td>Teleport you to your last used bed.</td>
</tr>
</table>

### Away From Keyboard
If you need, for any reason, let other players know you’re not behind the computer, there’s a command for that. Enter **/afk** and after 10 seconds you’re marked as afk.

Note that by default after 10 minutes of inactivity, you’ll be marked afk also.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/afk</td>
  <td>Mark yourself as away.</td>
</tr>
</table>

### Locate another player
If the server admin allows it, you can get the coordinates and gamemode of another player. Obviously not enabled on most PVP servers.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/locate <i>player</i><br>
      /gps <i>player</i><br>
      /loc <i>player</i><br>
      /playerinfo <i>player</i></td>
  <td>Returns XYZ coordinates of <i>player</i> including dimension and gamemode.</td>
</tr>
</table>

### Request help from an op
If there is a problem and you need the help from an op, you can issue a ticket. An op can read it even when you’re offline. No promises are made!

<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/ticket new <i>category message</i><br><br>
  Note that category is predefined by the server. <br>
  By default <i>griefing</i>, <i>overflow</i> and <i>dispute</i>.</td>
  <td>Issue a ticket. Position is stored with the ticked. Be very brief because only one line of text is stored.</td>
</tr><tr>
  <td>/ticket list</td>
  <td>Lists all open tickets.</td>
</tr><tr>
  <td>/ticket view <i>id</i></td>
  <td>View a single ticket. Replace <i>id</i> with the number of the ticket.</td>
</tr>
</table>

### List all online players
And show how many slots are left for new players to join. Same as always, you enter **/list**.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/list</td>
  <td>Returns all currently connected players and how many slots are left for others to join.</td>
</tr>
</table>

### Send a message to an offline player
So you made a wonderful castle somewhere and you want your buddy know about it but your buddy is not online! One way is to leave a sign at their place but then everyone who pass by can read it. So how to leave a message for your buddy only? Send a **/mail**!
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/mail send <i>player message</i></td>
  <td>Send a one-line message to player.</td>
</tr><tr>
  <td>/mail read</td>
  <td>Read a received mail from another player.</td>
</tr><tr>
  <td>/mail readall</td>
  <td>Read all received mails from other players.</td>
</tr>
</table>

### Have you seen?
Sometimes you wonder where the heck is my buddy? We would meet at this time on the server but I can’t find their nickname on the **/list**! Luckily you can ask the server when someone was last online with **/seen**. The server will reply when the player you are looking for was last seen logged in. Or is logged in even.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/seen <i>player</i></td>
  <td>Check when <i>player</i> has been last seen online.</td>
</tr>
</table>

### Suicide
In the event you want to kill yourself, I don’t ask questions why, you actually can. When you enter **/kill** on the chat, you kill yourself. Must be horrifying for bystanders to witness that final act. And even more terrifying way exist by setting yourself on fire. But if you change your mind after, you can run into water if it’s nearby.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/kill</td>
  <td>Kill yourself at the spot.</td>
</tr><tr>
  <td>/burn me</td>
  <td>Set yourself on fire. <br>
    Only kills you when you have only a few hearts left.</td>
</tr>
</table>

### What’s the lag?!
Sometimes it looks like ages until that cobblestone finally gets mined. Is there some lag? The check is the network connection to the server is still OK you can **/ping** the server. It will reply with **Pong! 1305ms.** It looks like the internet is a bit busy because it takes over a second to reply.
<table><tr>
  <th>Command</th>
  <th>Explanation</th>
</tr><tr>
  <td>/ping</td>
  <td>Checks the network lag between you and the server in milliseconds.</td>
</tr>
</table>