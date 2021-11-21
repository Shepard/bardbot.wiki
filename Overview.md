Bard Bot is a Discord bot designed to support players of roleplaying Discord servers through the use of various commands. It can be thought of as a narrator that tells of your glorious tales!

The main incarnation of the bot is called [Jaskier](https://witcher.fandom.com/wiki/Dandelion/Netflix_series) but anyone can take the code and use it to [host their own bot](https://github.com/Shepard/bardbot/blob/master/README.md#running-the-bot-yourself).

## How to use the bot

### Bookmarks

One of the main features to support roleplay is to create a bookmark that is linked to a message. The idea is that as you head into another session of roleplay, you create a bookmark to the beginning of it. The bot will post a message for this bookmark to a specific channel and that bookmark will point right at your message at the beginning of your roleplay session. This creates an overview of all the sessions that happened (some might even happen in parallel in different channels) and helps people catch up easily later on.

There are two ways to create bookmarks.

The `/bookmark` command can be used to create a bookmark as you start a roleplay session (or whenever else you feel like you need to). It needs to be followed with some text that describes the event currently happening. The command will trigger the bot to create a message in the current channel where it just prints out the text you gave it. It will also post a message to a specific bookmarks channel; that message will contain a link to the message in the current channel and also show the event text again. This way you can easily jump to the point in the conversation where the command was used later on.

Another way to create bookmarks is via a context menu. This is only available in the desktop version of Discord for now. Right-click any message and select "Apps" -> "Bookmark". The bot will now create a message in the bookmarks channel, same as with the `/bookmark` command, but using the text of the message you clicked on as the event text of the bookmark.
The main purpose of creating bookmarks this way is to be able to create them after the fact. For example if someone forgot to start their session with the `/bookmark` command or you think there needs to be an additional bookmark to a message that others didn't consider bookmark-worthy.

A word of warning: While the link created directs members to the corresponding message well on desktop - on mobile versions of Discord this is not always the case. You will be directed to the correct channel but not always to the direct message. We can only hope that Discord fixes this in the future.

### Go to

Another important feature to help people catch up with all the roleplay that happened is the `/goto` command. The assumption is that your roleplay server has multiple channels in which roleplay can happen, one for each location in your world. During roleplay, people might move between these locations and thus conversations and narration move from one channel to another. This can be quite hard to follow, especially if there is a lot of action happening in different channels at the same time or if you're not reading it live as the story unfolds but try to catch up later on.

The `/goto` command can create a connection between between channels as one or more players transition from one channel to another. Use the command in the channel that you are "leaving". The command has two parameters, one required and one optional. As the first parameter, you need to name the destination channel that your character wants to "go to". As a second parameter you can optionally add some flavour text to describe the action of leaving.

The command will trigger the bot to post two messages: one in the current channel and one in the destination channel. It will connect these two messages by putting links in them that point to the other message.

As with the bookmarks, goto messages have the same problem of links not working very well in Discord's mobile apps.

### Quote

This is not necessarily a roleplay-supporting feature but more a fun thing that comes with it.
Has someone said something remarkable or funny that you want to conserve for posteriority? You can do so by right-clicking their message and selecting "Apps" -> "Quote". As with the bookmark context menu feature, this is only available in the desktop version of Discord.
The bot will create a message in a specific channel for collecting quotes where it cites the message you clicked on and also links to it.

### Names

Discord lets people change their nicknames per server. This creates some fun opportunities for roleplay. Not only can you change your nickname to that of your character on that server, but you can also take on different roles entirely.

The `/names` command creates a snapshot of (almost) everyone's current server nicknames: It posts a message with a line for each user (that has set a server nickname that is different from their user's nickname), where each line shows the current nickname of that user along with a "mention" of that user which works as a link to their profile and also auto-updates to whatever their server nickname currently is. That way you can compare the past (the point in time where the command was used) to the present.