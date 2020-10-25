## Welcome to the wiki of my Discord Bot script.
The script is written using Squirrel and runs on **Luckshya's sleepy-discord module for Squirrel(VC:MP)**. I will be listing the necessary points so that it becomes easy for everyone to use. Refer to [Lucksha's Sleepy Discord Module Wiki](https://github.com/Luckshya/sleepydiscord-squirrel/wiki), for the basic understanding of the script. I use the script with internal cache enabled.
Here's a list of extra things added by me:
1. `channels <- {};`
* This is used to store the channels IDs with an alias in a table.
* For example, `channels = {"global" : "channel-ID"};`, this will return `channel-ID` as [Channel's](https://github.com/Luckshya/sleepydiscord-squirrel/wiki/Class.SqDiscord.Channel) ID. The channel ID is supposed to be an integer. 
* Here's how to get channel ID of necessary channel: [Discord's guide to fetch channel/server/user ID](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

**NOTE**: You can use this for multiple channels, as per your bot usage.

2. `local role, lvl;`
* These local values will be used and called to identify the users' highest role.
* I used `array.find()` function to make it work, this will find the roles in the users' `Roles` array and check for the highest one and return the output accordingly.
* Refer to the script for extended example, and to get the role IDs, follow this link: https://discordhelp.net/role-id

**NOTE**: You can add multiple roles to be used.

3. `function`
* [GetTok](https://github.com/Anish87/discord-squirrel/wiki/GetTok)
* [NumTok](https://github.com/Anish87/discord-squirrel/wiki/NumTok)
* [EchoMessage(message)](https://github.com/Anish87/sicord-squirrel/wiki/EchoMessage)