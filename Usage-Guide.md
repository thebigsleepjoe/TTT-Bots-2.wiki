# Usage Guide

## The Basics

### Creating a P2P server
At the Garry's Mod main menu:
1. Go to Start New Game
2. Select TTT/2

![image](https://github.com/thebigsleepjoe/TTT-Bots-2/assets/23226761/a78ea6c6-2721-4f8b-bb30-6c33e71a62fe)

3. Pick any of the following options, depending on how many players you want to have

![image](https://github.com/thebigsleepjoe/TTT-Bots-2/assets/23226761/8f6f7c01-6cf3-4ae0-ab6b-1392380d7962)

4. Click Start Game

### Adding Bots to the Server
There are a few ways to accomplish this:
1. Use the console command, `ttt_bot_add X`, where X is the number of bots.
2. Use the chat command, `!botadd X`, where X is the number of bots.
3. Set a quota with the console command, `ttt_bot_quota X`, where X is the number of bots to have in the game.**
4. Set a quota with the chat command, `!botquota X`, same as above.**

** Note: The quota behavior changes if the convar `ttt_bot_quota_mode` is set to `exact` or `fill`. If set to `exact`, then there will always be X bots in the game; if set to `fill`, the mod will add/remove bots as players leave/join respectively, until X slots are filled.

### Helpful Commands
Chat commands always start with `!bot`, while console commands will always start with `ttt_bot_`
* `!botkickall` - Kicks all bots from the game instantly and sets the quota to 0. Useful for if you have a friend complaining about the bots.
* `!botadd X` - Does what you think it does. Adds X bots to the game instantly.
* `!botdescribe X` - Prints out a list of bot X's traits. This can be helpful if you think one of them is acting weird or if you are curious as to one of their traits.
* `!botdifficulty X` - If given a number 1-5, will set the difficulty, with 1 being easiest and 5 being hardest. If a quota is set, then bots will be kicked out (if they are dead or there isn't a round active) to bring in harder ones. You can skip including X and just do `!botdifficulty` to get the current difficulty.
* `!botquota X` - Sets the quota of bots to have in the game to X. If 0, then the game will stop managing bots automatically.
* `!bothelp` - Displays a comprehensive list of chat commands


### Basic Configuration
This mod prides itself on being highly configurable and having many things the user can tweak. Among the many options, here are some that you may find particularly useful. Note that if it starts with "ttt_bot_", it's a console variable.


* `ttt_bot_difficulty X` - The difficulty of the mod, as an integer, from 1-5. Note that setting the difficulty outside this range will cause errors.
* `ttt_bot_quota X` - The target number of bots in the game. If set to 0, no bots will be added or removed.
* `ttt_bot_allow_leaving 0/1` - Whether or not a bot will stay in the game when it gets too bored or angry. A bot will rejoin after some seconds delay. It is only recommended to disable this if you don't want any bot downtime, but you also don't want to enable quota (quota removes the rejoin delay)
* `ttt_bot_rdm 0/1` - Whether or not bots will RDM. A bot will only RDM if it has an applicable trait or if it is bored/angry. They will prefer to target whoever killed them last round and will typically be satisfied after their first RDM.
* `ttt_bot_language X` - A shortened language, such as "en" or "es", that the addon will use in text form (chat, notices, etc.). Please note that only English (en) is supported as of writing, but other language packs may come along from other people.
* `ttt_bot_name_prefixes 0/1`*** - Whether or not bots will have their names prefixed with [BOT]. 1 = on, 0 = off.
* `ttt_bot_pfps_humanlike 0/1`*** - Whether or not bots will be assigned humanlike (ai-generated) avatars or just use a generic bot picture.
* `ttt_bot_emulate_ping 0/1`*** - Whether or not bots will simulate ping on the scoreboard.
* `ttt_bot_cheat_know_shooter 0/1` - Whether or not bots know who started a gunfight when they are witnessing one; greater suspicion is given to the one who started it.
* `ttt_bot_cheat_redhanded_time X` - The time, in seconds, that bots will know a person killed someone else just by looking at them. This cheat feature exists to prevent stupid situations from happening where it'd be obvious to a human who killed who.
* `ttt_bot_cheat_traitor_reactionspd 0/1` - If enabled, traitor bots will face no delay to killing their targets, which gives them a competitive advantage.
* `ttt_bot_reaction_speed X` - The minimum number of seconds, internally scaled by difficulty, it takes for a bot to start shooting someone who pissed them off. At difficulty 3 ("normal"), X is the exact delay the mod uses.
* `ttt_bot_chatter_lvl` - An integer from 0-3. 0 = NO text chat, 1 = Critical only (e.g., KOS), 2 = Callouts only (KOS, gunshots, etc), 3 = everything.
* `ttt_bot_attack_delay X` - The time, in seconds, a traitor must wait before randomly starting to shoot someone. Note that this does not affect traitor plans. (see advanced configuration for an explanation of that)
* `ttt_bot_names_allowcommunity 0/1` - Useful to disable if you want to show this mod to your grandma. Community names may be inappropriate or offensive.

***: If these three settings are configured to make bots blend in, a mandatory notice will be printed in chat every round, notifying the humans on the server that there are bots in the match. Trying to circumvent this feature may subject you to Garry's Mod TOS. These features exist for fun and to be used responsibly in a private server ONLY.