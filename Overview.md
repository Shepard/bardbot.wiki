## Introduction

Bard Bot is a Discord bot designed to support players of role-playing Discord servers through the use of various commands. It can be thought of as a narrator that tells of your glorious tales!
The focus is on features for [narrative role-playing](https://en.wikipedia.org/wiki/GNS_theory#Narrativism), [storytelling](https://en.wikipedia.org/wiki/Storytelling_game) and [collaborative fiction writing](https://en.wikipedia.org/wiki/Collaborative_fiction).

The main incarnation of the bot is called [Jaskier](https://witcher.fandom.com/wiki/Dandelion/Netflix_series) but anyone can take the code and use it to [host their own bot](https://github.com/Shepard/bardbot/blob/master/README.md#running-the-bot-yourself).

## How to use the bot

### Starting a new chapter: Bookmarks

So you're heading into another session of role-play and you start writing your story, interacting with others, producing a lot of text. How will people be able to keep track of this, especially if they want to catch up on what happened later on?
With bookmarks you can create starting points for them that direct them to the beginning of a role-play session (or chapter in the lore). Bookmarks will be posted to a specific channel that will serve as an overview of the different threads of role-play that happened (some might even happen in parallel in different channels).

There are two ways to create bookmarks.

The `/bookmark` command can be used to create a bookmark as you start a role-play session (or whenever else you feel like you need to). It needs to be followed with some text that describes the event currently happening. The command will trigger the bot to create a message in the current channel where it just prints out the text you gave it. It will also post a message to a specific bookmarks channel; that message will contain a link to the message in the current channel and also show the event text again. This way you can easily jump to the point in the conversation where the command was used later on.

Another way to create bookmarks is via a context menu. This is only available in the desktop version of Discord for now. Right-click any message and select "Apps" -> "Bookmark". The bot will now create a message in the bookmarks channel, same as with the `/bookmark` command, but using the text of the message you clicked on as the event text of the bookmark.
The main purpose of creating bookmarks this way is to be able to create them after the fact. For example if someone forgot to start their session with the `/bookmark` command or you think there needs to be an additional bookmark to a message that others didn't consider bookmark-worthy.

A word of warning: While the link created directs members to the corresponding message well on desktop - on mobile versions of Discord this is not always the case. You will be directed to the correct channel but not always to the direct message. We can only hope that Discord fixes this in the future.

Using the bookmark feature requires the server admin to do some initial [setup](#channel-setup) on the server.

### Linking threads across channels: Go to

As you write down a thread of lore (not a thread in the Discord sense) and role-play with others, you might want to move and continue this thread in another channel at some point. This is especially the case if your role-play server has multiple channels in which role-play can happen, one for each location in your world. This can be quite hard to follow, especially if there is a lot of action happening in different channels at the same time or if you're not reading it live as the story unfolds but try to catch up later on.

The `/goto` command is a feature that helps you create this connection between channels as one or more players transition from one channel to another. In combination with bookmarks it lets people follow threads of role-play much easier. Use the command in the channel that you are "leaving". With the `destination` parameter you name the destination channel that your character wants to "go to". With the `action` parameter you can optionally add some flavour text to describe the action of leaving.

The command will trigger the bot to post two messages: one in the current channel and one in the destination channel. It will connect these two messages by putting links in them that point to the other message.

As with the bookmarks, goto messages have the same problem of links not working very well in Discord's mobile apps.

### Narrating

`/bookmark` and `/goto` are two ways in which you can tell your story through the bot, but they're restricted to two very specific use-cases.
If you just want to do some broad narration from the perspective of the bot, you can use the `/narrate` command. It makes it simply send a message with the text you entered in the `story` parameter of the command.

### Alternate characters

Most of the time you will probably role-play as your character by sending messages from your own account. Setting server nicknames or even server avatars and bios are a good way to adjust your account to a role-play server and make it represent your main character.

But sometimes you want to play more than one character - you will have secondary or alternate characters or even bring in NPCs (potentially shared by the group of players) and make them say stuff (which, arguably, would make them PCs).

The alternate character system lets you do that: `/alt` will let you speak as another character. It will make the bot send a message that looks like it was sent by someone with a different name and avatar. Using the parameter `name` you can choose the alternate character to use and the parameter `message` contains the message you want to send.

Obviously sending messages under different names and avatars would create opportunities for spamming that cannot be traced to a person. Therefore this feature has some restrictions and the bot provides means to [trace the messages back](#little-helpers-delete-and-who-dunnit) anyway.
First of all the characters to be used have to be [created by a server admin](#configuring-alternate-characters) first. Each alternate character is only usable by a specific user or by a Discord role.
Additionally, alternate characters can only be used in role-play channels (so this feature requires the server admin to do some initial [setup](#channel-setup) on the server to define which channels are role-play channels).

### Finding characters: Where

If you use channels as locations in your role-play world, the question might arise where your character currently is in the world - especially if you haven't played for a while.
`/where` will make the bot try to locate the last role-play channel where you (or another player) were active. Whether that's because you sent a message there yourself or because you used one of the bot's commands like `/bookmark`, `/goto`, `/narrate`, `/alt`.

If you use the command on its own, it will try to locate you. If you supply the optional parameter `user`, it will try to find that user instead. The bot will then reply with a message (only visible to you) that points to the last message it found for that person in any of the role-play channels.

Note that this requires role-play channels to be [set up by the server admin](#channel-setup) first.

### Randomness / [Flipism](https://en.wikipedia.org/wiki/Flipism): Coin flipping and dice rolls

Even in narrative-driven role-play, randomness can make things more fun by bringing in an element of uncertainty, whether you let your character decide between two options at the flip of a coin or roll some dice to decide the extent of an action.

`/cointoss` does just that: The bot flips a coin and tells you if it landed on heads or tails.

`/roll` lets you roll some dice. Using the parameter `notation` you tell it how many dice you want to roll and what number of faces the dice should have.

The way you enter this is by using [dice notation](https://en.wikipedia.org/wiki/Dice_notation) as found in many tabletop games. The bot will then tell you the result for each dice as well as the sum of all dice.

It only supports basic versions of this notation like "d6" (roll a single 6-sided dice) or "3d20" (roll three 20-sided dice). The dice available are the standard Dungeons & Dragons ones: d2, d4, d6, d8, d10, d12 and d20. You can roll up to 20 dice at a time. You cannot roll multiple dice with different numbers of faces at once.

### Keeping memorable quotes

This is not necessarily a role-play-supporting feature but more a fun thing that comes with it.

Has someone said something remarkable or funny that you want to preserve for posteriority? You can do so by right-clicking their message and selecting "Apps" -> "Quote". As with the bookmark context menu feature, this is only available in the desktop version of Discord.
The bot will create a message in a specific channel for collecting quotes where it cites the message you clicked on and also links to it.

Using the quote feature requires the server admin to do some initial [setup](#channel-setup) on the server.

### Capturing and preserving server nicknames

Discord lets people change their nicknames per server. This creates some fun opportunities for role-play. Not only can you change your nickname to that of your character on that server, but you can also take on different roles entirely.

The `/names` command creates a snapshot of (almost) everyone's current server nicknames: It posts a message with a line for each user (that has set a server nickname that is different from their user's nickname), where each line shows the current nickname of that user along with a "mention" of that user which works as a link to their profile and also auto-updates to whatever their server nickname currently is. That way you can compare the past (the point in time where the command was used) to the present.

### Little helpers: Delete and Who dunnit

If you send a message by mistake in Discord or made a typo, this can easily be fixed by editing or deleting your message. If you triggered the bot to send a message however, these means are not available. To work around this, a "Delete" option is available under "Apps" in the context menu of messages (in the desktop client only for now). This lets you delete messages sent by the bot on your behalf (quotes and bookmarks created by you, the bot's reply to `/bookmark`, `/narrate`, `/names` and `/goto`, the message in the destination channel associated with `/goto` and `/alt` messages) as well as quotes that weren't created by you but where you were quoted (for the sake of fairness).

In a similar vein, since messages sent by the bot aren't always connected to a user in an obvious way, you might want to find out who made the bot send a message. This is mostly needed for bookmarks and quotes and `/alt` messages where you can't see the user who used the command above the message.
The "Who dunnit?" option, also under "Apps" in the context menu for messages, will figure this out for you and reply with a message (only visible to you) telling you who triggered the bot to send a message.

## Configuring the bot on a server

Once the bot has joined your server, there are a few steps you should take to unlock all of its features.

### Channel setup

The `/config` command lets you change the configuration of the bot in your server. The command is only available to users who have a role with the "Administrator" permission in that server. It has a few sub-commands:

- `/config set` will let you pick a channel for posting bookmarks in and/or a channel for posting quotes in. This is necessary if you want to use either of those two features.
- `/config reset` will let you clear some or all previously configured options. This is useful if you want to turn features like bookmarks or quotes off again.
- `/config add role-play-channel` will let you define which channels in your server are used for role-play. These are usually channels representing locations in your world. Setting role-play channels is necessary to make the `/where` and `/alt` commands work. You can optionally set a `channel` parameter to define the channel you want to at. If you leave it out, the current channel in which you are using the command will be added.
- `/config remove role-play-channel` lets you remove a channel from the list of role-play channels again. It has the same optional `channel` parameter.
- `/config show` shows you the current state of the configuration (reply only visible to you).

Some commands like `/bookmark` only become available once you configured the necessary options for them. It might happen that something gets messed up and the commands do not become available. In this case you can call `/refresh-commands` to attempt to fix this.

### Configuring alternate characters

In order to let users use alternate characters, an admin first needs to create some. This is what the `/config-alt` command is for. Like `/config`, it is only available to users who have a role with the "Administrator" permission in the server.

- `/config-alt add` lets you add an alternate character. You need to supply a `name` (the nickname that will show with posts of the alt) and define who can use it via the `usable-by` parameter which can be set to either a single user in the server or a Discord role of users to make it available to multiple people. Optionally you can define the avatar that the alt will be shown with using the `avatar-url` parameter which needs to be set to a URL of an image uploaded somewhere on the Web. Make sure to pick an image with small dimensions to reduce the amount of data users need to load, ideally something between 100 and 300 pixels in each dimension. If you don't set an avatar during creation of the alt, the bot will randomly pick an image from a predefined set of classical portrait paintings.
- `/config-alt edit` lets you change information of a previously created alt. The `name` parameter is used to identify which alt you want to edit. All other parameters are optional and will only adjust the alt if provided. `new-name` lets you change the name of the alt, `usable-by` will change who can use it and `avatar-url` lets you set a new avatar. Messages previously sent by this alt are not affected by these changes and will keep their name and avatar.
- `/config-alt delete` lets you delete an alt identified by the `name` parameter. It will not be usable anymore in the future but existing messages sent by it so far remain untouched.
- `/config-alt show` will let you see which alts currently exist. If you provide a `name` it will show you all configured details of that alt. If you don't, it will show a list of all alt names that exist on the server.

## Roadmap

I still have plans and ideas for how to extend the bot in the future. Any input on this is very welcome!

### Role-play features

- Location and scene art: I want to find ways to include art created for role-play worlds in the bot's functionality. One way would be to let people upload drawings of locations represented by the configured role-play channels. Commands like `/bookmark` and `/goto` might then randomly pick an image from the ones uploaded for that location and show it with the message. Maybe people could also upload drawings of events in the lore of the world - and a new command could randomly pick one of those images and show it for people to enjoy. This idea isn't fully fleshed out yet, so suggestions are welcome.
- Bring more randomness, uncertainty, unexpectedness into role-play.
  - Admin defined NPCs with random answers.
  - Pre-written adventures that the players can go through, maybe by voting on the next step.
  - Admin defined events, random events, stories.
  - Challenging other players to determine a winner, e.g. via rock paper scissors or a coin toss.
- Saving information about characters (location, items, alignment, other attributes) and maybe about factions. Not entirely sure what this would be used for and it might be slightly out of scope since the bot is more about narrative / storytelling role-play rather than simulation-based role-play systems. Maybe a more narrative approach would be to save character bios and other lore information in the bot and provide it on command.
- Explore other opportunities to support [worldbuilding](https://en.wikipedia.org/wiki/Worldbuilding).

### Other changes to the bot

- Editing bot messages: Discord is working on letting bots open modal dialogs with text fields. I might be able to use this to let users edit certain messages sent by the bot (e.g. `/narrate` or `/bookmark` replies), instead of having to delete and re-send the message. This is especially useful if more messages have already been posted after the one you want to change, so deleting and re-creating it is not an option.
- Uploading alt avatars: Discord is working on letting users upload attachments when using commands. I can use that for `/config-alt` to let users upload their avatar images instead of having to provide a URL.
- Internationalisation: The bot's commands and message texts will be translated to a few other languages. I'm just waiting for Discord to add support for this (which should arrive soon).
- Command permissions: Discord will soon release a new permission system for commands. This will make it easier to restrict commands like `/config` to users with certain permissions (without requiring the server owner to have a role with the admin permission). It will also let server owners change who can use commands. For example they could allow users with a certain role to use `/config-alt` for creating alternate characters.
- Simplify configuration with modal dialogs containing forms, once Discord added support for those.
- Make sure the bot is ready to be used on other servers / many servers, depending on how popular it gets.
