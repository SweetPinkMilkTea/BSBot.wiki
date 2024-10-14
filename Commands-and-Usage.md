Shenzhia has many different commands. This section explains what every command does.

## Regular Commands

### `/autosync`
Autosync automatically requests profile data for you. Once the command is passed by a user it will stay active indefinitely.

This command can only be used, if a user:
- has linked at least one profile
- has successfully executed a `/performance` command while their tag was linked

### `/bling`
Get information on how much bling you will get next trophy reset. Also displays how much trophies you will lose as well.

### `/gallery`
Shows all Shenzhia artwork that has been done by artists.

### `/gpt`
> [!NOTE]
> This command can only be used when an OpenAI API key has been set up.

Allows for interacting with the GPT LLMs by OpenAI.
Use `/gpt status` to check how much you can prompt, `/gpt prompt` to make your requests.

> [!TIP]
> Use the following options to further enhance your experience with the command.
> | Option | Required Values | Default Value | Function|
> | --- | --- | --- | --- |
> | `export` | True/False | False | Create a text file with the response instead of sending in chat. Automatically enables self when the response is too long. |
> | `model` | GPT 4o mini/GPT o1 mini | GPT 4o mini | The model of choice to use. |
> | `temperature` | 0 - 200 | 0 | Level of focus on the prompt. The higher, the more randomness gets added to the response. |
> | `chain` | True/False | False | If enabled, creates a conversation from all previous prompts/responses. Sending a "non-chain" will reset the conversation. |
> | `cap`| True/False | True | If `True`, enforces a ~1k token limit on conversations. If a chain exists, `cap` will get automatically disabled. |

### `/history`

Displays your Trophy/TSR-Progression in a graph.
You can choose if the graph shows the last 30/90 days or all available data with the `timespan` argument.

### `/hyperchargecount`
> [!NOTE]
> - This command is sadly necessary, as the Brawl Stars API does not transmit any data containing Hypercharges.
> - This command can only be executed by uses who have linked at least one profile.
> - This command is used for interacting with `/progression`.

Set how many Hypercharges you currently have. Either set explicitly or add onto an existing record.

### `/leaderboard`
> [!NOTE]
> This command is incomplete but functional. It will be expanded upon in the future.

Shows the 9 best users of Shenzhia by their highest achieved TSR.

Updates to the leaderboard occur when the `bs_player_leaderboard()` coroutine runs (every 3 hours).

### `/mastery`

Shows the 12 highest mastered brawlers of the selected profile. Also shows the amount of brawlers in every mastery tier.

The selected Profile also gets assigned a MR (Mastery Rating). More info in the Terms.

### `/matchanalysis`
> [!TIP]
> Terms specific to Shenzhia are used here. View the `Terms` section in this wiki to search them up.

Gets a match from your (or the specified profiles) battle log and analyses all of its participants like in `/performance`.

The following is displayed when running the command:
- Every participating players:
  - Picked brawler and their trophies, power, gadget/star power/gear status
  - Current total trophies
  - Current TSR and associated rank
- Differences in your and the opposing teams:
  - Average brawler trophy count
  - Average total trophy count
  - Average TSR

> [!NOTE]
> Evaluation is only available for 3v3, 5v5 or Solo Showdown matches with all player slots filled. 

### `/performance`
> [!TIP]
> Terms specific to Shenzhia are used here. View the `Terms` section in this wiki to search them up.

Evaluates your profile on the basis of your Trophies and Ranked data ([within limits](##About-the-Brawl-Stars-API)).

The following is displayed when running the command:
- Profiles current and highest Trophies
- Profiles current and highest recorded TSR
- If the Discord User which the profile is linked to is in the TSR Leaderboard
- The profiles 9 highest brawlers in Trophy League which also have:
  - Current and highest achieved trophies
  - The Brawlers tier
  - Whether the brawler has a Gadget, a Star Power and/or up to 2 gears equipped
  - The brawlers individually calculated TSR
- If not the first request, the difference of Trophies (and TSR, if applicable) to the previous request
- Your last and highest scanned Ranked rank.
- Your win rate and current win/loss streak - derived from your log
- Autosync status (Available for linked profiles in Slot 1 of a user)
- ABT, ABP, SDR, WD and SF (Read more about them in the `Terms` section in this wiki.)

Certain information may not be shown under certain circumstances, either if they are not available or if certain conditions are (not) met.

If multiple profiles are linked, all of them are requested simultaneously. Switch viewing profiles with the arrow buttons available under the sent embed.

### `/profilelink`
Adds or removes a tag to your linked profiles or lists all of your current linked profiles (depending on what is passed in `mode`).

A total of 5 profiles can be linked at once.

### `/progression`
Shows how much resources you have to collect to be able to max out.
Additionally, a percentage value is given out as well, telling you how far along the way you already are. The status of your brawler power, as well as your battle items is displayed too.

With the `advanced` argument, more stricter requirements for brawlers to be considered "maxed" can be enabled.

> [!TIP]
>
> The requirements for "maxing out" per brawler are as follows: 
> | Standard | Advanced |
> | --- | --- |
> | Power 11 | Power 11 |
> | 1 Gadget | 2 Gadgets |
> | 1 Star Power | 2 Star Powers |
> | 2 Gears | 5 Gears |

### `/randomimg`
Sends a random image from imgur. Enabling `hidden` makes you able to spam this without regrets (probably)

### `/roll`
Roll virtual dice. The number of sides and amount of dice can be set within limits.
- `maximum` : 1 - 9,999,999
- `multiplier` : 1 - 10 (1 implied)

### `/shuffle`
Randomly chooses between different options in a passed list.

Seperate arguments with `,`.

> [!NOTE]
> Avoid using leading or trailing commas, as well as commas inside arguments to prevent unexpected results.

### `/status`
Tests the connection to the APIs (and by extension if the bot is alive).

Displays errors when they occur.

### `/whois`
Returns all Brawl Stars Profiles that are linked to the specified Discord User-ID.

## "Admin-Server"-specific Commands
> [!NOTE]
> Any commands not explained here are only for testing purposes and do not have any utility.

> [!CAUTION]
> Most of the commands in this section have a major (indirect) impact on the operation of the bot. Take precautions to not let malicious actors access these commands.

### `/close`
Ends the program. Useful if you don't have access to the host at the time.

Setting `quick_restart` to `True` will skip Autosync on the next Startup.

### `/export`
Get any file within the `shenzhia` directory. To get a file in a subdirectory, use a pattern like this: `subdirectory/file`

Setting `listdir` to `True` will instead list everything inside the directory specified in `query`.

### `/forcerefresh`
Rerun a task ahead of schedule. This doesn't affect the regular executions of the task.

### `/ip`
Show the IPv4 Address currently in use by the host device running the bot.

### `/linknames`
Fetch the Discord-Usernames of every user that has linked at least one profile. Names are linked to User-IDs.

If a username cannot be fetched (e.g. the user is not sharing a server with the bot anymore), the ID is used as the name instead.

> [!TIP]
> Normally, a link is established when a user links the profile. This command can be used to correct faulty links or renew them to update the names.

### `/reloadjson`
Rewrites the constants that are set at the beginning of the program.

> [!TIP]
> For devs: If any additional constants are added, adding the load process within the coroutine is a good idea.

### `/say`
Let the bot say anything wherever you want.

Use a Channel ID to point to the correct place.

### `/silenceverbose`
Mute the status information posted in the logging channel.

The amount given in `duration` is equal to the amount of minutes logging will be suppressed. If 0 is passed, logging will be enabled unconditionally.

### `/tokenswitch`
Replace the Brawl Stars API token with another one.

> [!NOTE]
> Your input will not be checked for validity, be sure you copied the the token correctly.