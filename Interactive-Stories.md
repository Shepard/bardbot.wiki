## Playing stories

Stories, once [set up](#adding-stories-to-your-server) by an admin of the server, can be played by anyone using the `/story` command.

### Finding and starting stories

If you see a public post about a story in a channel (this happens when a server admin publishes it there) and are interested in playing that story, you don't even need to use any commands at all! You can just press the "Start playing" button under it and the story will start!

But if you want to see which (other) stories are available to play in a server first, you can use the command `/story show`. You can use this command anywhere in the server and the reply is only visible to you. This command will show a list of all stories and their authors. Under the list is a select menu where you can pick one of the stories from the list. Once selected, you get a detailed view of the individual story, showing you its author, title and a teaser text, as well as a button to start playing it. You can get to the same detailed view by using the `/story show` command but filling in the `title` parameter which offers you a list of stories to search through.

Apart from starting stories by pressing buttons, you can also start a specific story using the `/story start` command. Again, the `title` parameter lets you search through the list of stories to pick one.

Some stories might be more hidden and not available to play this way. For example, you might not find them using `/story show`. The post with the play button for them might be in a hidden channel. Or you might only be able to see them when they get recommended to you at the end of another story.

### Playing

Stories are a single-player experience. Playing them happens entirely in your direct messages (DMs). For this reason it is important that the bot is allowed to contact you via DMs. If you haven't changed any settings, this should work fine. However if the bot can't DM you, check the following: In the server where you are interacting with the bot, open the server's menu (where the server name is above the channel list), select "Privacy Settings" and make sure "Direct Messages" is activated (and potentially "Message Requests" as well). On mobile, these switches are found directly in the server's menu. Also, make sure you haven't blocked the bot.

When you start a story, the bot will send you a short intro message (together with buttons for restarting and stopping the story play) and then the story itself begins! The bot will send you the content of the story (lines of text, images, character speech) bit by bit as messages in your DMs. Be a bit patient: sometimes it might take a few seconds for messages to arrive since Discord only allows the bot to send so many messages at a time.

Eventually you will see a number of buttons and the messages stop. This is where the story becomes interactive! It gives you the choice of how to proceed. You can only click only one of the buttons. Once selected, the others will get disabled and the story continues, taking your choice into account.

Sometimes when you click a button, the story will request some textual input from you. A dialog will pop up and you can enter text in a field and then submit the dialog. The story can use that text however it sees fit - for example it might ask you for your name and then later use it to address you with that name. Once you submit the dialog, the story will select the button you clicked and continue. You can't generally change the text you entered later on - unless the story asks you for it again.

There is no time-out for playing a story. You can take however long you want to select a button!

Eventually, the story will come to an end, telling you in a short message that you finished the story and giving you the option (via a button) to play it again, if you want. Maybe you can achieve a different outcome this time?

### Managing your story play

You can only play one story at a time. Otherwise it could become confusing which story the messages in your DMs belong to. Because of this, it could happen that you didn't finish a story but now want to play a different story. The easiest way to switch to a different story is by just pressing buttons. When your previous story started, you got an intro message in your DMs which contained a button for stopping this story. Another way to see this button is when you try to start another story in a server while you're already playing one.

If you prefer to use commands, you can also stop your current story play via `/story stop` in the server.

If you got a bit stuck in a story and want to try playing it from the beginning, you can restart it at any time. This can also be done by simply pressing buttons, found in the same places as the stop buttons. Or, via the command `/story restart`. Note that doing this resets the story entirely and you will lose your progress!

Did you accidentally delete your DMs with the bot? Or lost track of which story you're playing and where you last left off for some other reason? Don't worry! Running `/story state` in the server where you started it will remind you of the story and the last steps in it in your DMs.

## Writing stories

Did you play some existing story and got an appetite for creating your own? You certainly can! All stories are created by users. And while writing them can get a bit technical, the basics are pretty straight forward.

### **ink** stories

Stories are written in [**ink**](https://www.inklestudios.com/ink/), a language developed by indie game studio [Inkle](https://www.inklestudios.com/) for their own games.
They have a [beginner's guide](https://www.inklestudios.com/ink/web-tutorial/) for writing stories for the Web which you can use as a starting point (ignore everything under "Exporting for web" as it doesn't apply to playing stories with this bot). If you want to dive deeper into the possibilities of the syntax, you can read the [full guide](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md) - it does get quite technical though!

On top of the **ink** syntax the bot accepts some additional embedded syntax described below that makes use of the possibilities of Discord to make playing stories there feel a bit more native and exciting.

If you want to make use of the full syntax available with **ink**, I recommend using the desktop tool [Inky](https://github.com/inkle/inky/releases). This is also the easiest way for you to export your story in the format that the bot accepts.

Since the **ink** syntax can be quite hard to get your head around, Inkle also provides a simpler tool to create interactive stories, called [inklewriter](https://www.inklestudios.com/inklewriter/). This is a visual web-based tool so you don't even need a desktop computer to write your stories!

Note that writing stories in inklewriter is much more limited and doesn't give you access to all the powerful syntax of **ink**. You _can_ use most of the additional syntax described below, considering the same notes about escaping **ink** syntax. (A lot of it doesn't need escaping for inklewriter itself, but once you turn the story into an **ink** file, it does.)

Getting the stories out of inklewriter in the right format is more complicated as well. You have to make an account in order to get the "share" button. When you click that, select "Get the story in Inklestudio's Ink format." This will lead you to a converter where you can download an `.ink` file. From there you need to use [additional tools to export](#exporting) to **ink**'s compiled `.json` format.

### Using **ink** syntax

Many of the features described below make use of **ink** [tags](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#tags) at the very top of your **ink** file. These are also known as global tags.
When you write your story with inklewriter, you can't really define global tags. So if you want to make use of those features, you have to edit the `.ink` file that you exported your inklewriter story to and add those tags in there manually.

When writing choices, the default behaviour in **ink** is to repeat the text of the choice that was selected as a printed line. This makes sense in an interface where the choices are hidden after selecting them. With the way the stories run in the bot however, you will always be able to see the previous choice buttons and the selected one is clearly marked. So there is no _need_ to print them again. I therefore recommend to [wrap your choices in square brackets](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#suppressing-choice-text), which will tell **ink** not to print them again.

### Metadata

To make your story discoverable and tell users a bit more about it (so they know if they want to play it or not!), you can add some additional information to it.
At the moment, a story can have a title (required), an author and a teaser text. These can all be entered when [uploading the story to the server](#adding-stories-to-your-server), but since this is typically done by the server admin and they would have to ask you for that information, it's easier to just include it in the story file. This information will then be picked up automatically when the story is uploaded.

You can do this via some global tags, as follows:

```
# title: A Study in Scarlet
# author: Arthur Conan Doyle
# teaser: A detective story featuring Sherlock Holmes and Dr. Watson.
```

The title and author tags are limited to 100 characters each and the teaser is limited to 1000 characters. If your tags are longer than that, the rest will just be cut off.

### Embedding images

Story files cannot include any additional files directly in them. But you can still have images in your story just by linking to image files on the Web!

If you write a message in Discord which contains the URL of an image, Discord will automatically turn that into that image and show it in the message. (If the message only contains the URL, it gets replaced by the image. If there's text around it, the URL will stay inside of the text and the image appears below.)
Since the bot sends your story content as messages, the same works in stories too!

Note that if you just put a URL in an **ink** file, some parts of it will be interpreted as **ink** syntax, so you need to tell **ink** to not interpret it by escaping those parts. In particular the two double slashes need to be rewritten as `/\/`, otherwise **ink** will think you're starting a comment.

So the URL `https://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/A_seemingly_innocent_kitten_%28Pixabay%29.jpg/640px-A_seemingly_innocent_kitten_%28Pixabay%29.jpg` becomes

`https:/\/upload.wikimedia.org/wikipedia/commons/thumb/c/cc/A_seemingly_innocent_kitten_%28Pixabay%29.jpg/640px-A_seemingly_innocent_kitten_%28Pixabay%29.jpg`

If you have that on a line of its own, you will get a cat picture in its stead when playing the story!

### Discord formatting

Discord itself provides some [syntax for formatting your messages](https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-).
All of this can be used in your stories too - but there are some things to be aware of.

Some of the characters used for formatting in Discord are part of **ink**'s syntax too. In particular, `*` and `~` will be treated as **ink** syntax if they appear at the beginning of a line. In this case, you have to escape them to `\*` and `\~` respectively.

If you use multi-line code blocks using \`\`\` make sure that the lines of the code block end up in a single message (for example using the [`standalone` tag](#other-helpful-tags) if necessary).

If you're doing multi-line blockquotes with `>>>` Discord will turn the rest of the message into a blockquote. Since the bot combines multiple lines into single messages, this might extend further than you expect. To interrupt this blockquote, markup the first line you don't want to appear inside the blockquote with a `standalone` tag.

### Characters

Good stories have not only narration but also conversations between characters. In a video game, you will often see a big overlay of the character's portrait when they're talking. To convey a similar feeling, the bot supports some additional syntax to make character speech stand out a bit more. It will be shown in a box, what's known as an "embed" in Discord - you might know this from link previews.
By default, the box will show the character's name and optionally a little profile picture and a colour line at the side. To get an idea for how this will look, you can use the [Discord Embed Builder](https://autocode.com/tools/discord/embed-builder/) tool, open up the "Embed" section, select a colour, open the "Author" section and type in a name and an icon_url.

First, you need to define the characters you want to use in your story. This is done via a `character` global tag at the beginning of your story file. Characters need at least an identifier and a name and can additionally have an image and a colour. These are listed behind the tag separated by commas.

For the image, you need to provide a URL to an image file. Just like for [embedding images](#embedding-images) you need to escape some characters in the URL. The colour is defined as a hexadecimal colour value. It's easiest to use the colour picker in the Embed Builder tool and copy the value over. You _can_ write it with a `#` in front, however because that's special **ink** syntax, it needs to be escaped as `\#`, so it's easiest to just leave that out.

Examples:

```
# character: Doctor, Doctor
# character: Vader, Darth Vader, 000
# character: Lizzie, Elizabeth II, https:/\/upload.wikimedia.org/wikipedia/commons/6/66/Queen_Elizabeth_II_on_3_June_2019.jpg, \#9cc6c5
```

Now that these characters are defined, we can use them to mark up lines as character speech. To do this, simply prefix the line with the character identifier and a colon, like so:

```
Doctor: Geronimo!
Vader: Luke, I'm your father!
```

As long as the bot can find a character definition for the name in front of the colon, it will use that to put the line in an embed. Multiple lines by the same character are put into the same embed.

You might be wondering what the point of having an identifier **and** a name is. This simply lets you create multiple character definitions for one character, leaving the displayed name the same. The main use case is to show different facial expressions of a character:

```
# character: Albert, Albert Einstein, https:\/\/upload.wikimedia.org/wikipedia/commons/thumb/d/d3/Albert_Einstein_Head.jpg/360px-Albert_Einstein_Head.jpg
# character: Albert cheeky, Albert Einstein, https:\/\/upload.wikimedia.org/wikipedia/en/8/86/Einstein_tongue.jpg

...

Albert: It's me, Albert Einstein
Albert cheeky: E = mc²
```

The default way of rendering character speech shows a rather small image of the character to the left of the name. This might be too small in some cases, especially when you want to show facial expressions in the image, as in the example above.
Therefore, another syntax for character speech exists that lets you choose between three different styles of image sizes. This syntax uses a tag at the end of the speech line, instead of a prefix in the text.

```
Hello there # speech: Albert, large
It's me, Albert Einstein # speech: Albert, medium
E = mc² # speech: Albert cheeky, medium
Anyway... # speech: Albert
```

The `speech:` tag is followed by the identifier of a character and optionally an image size, separated from the identifier via a comma. There are three sizes available: `small` (the default when no size is provided or when using the prefix syntax), `medium` and `large`.
Again, using the Embed Builder tool you can get a feel for how this looks. Both `medium` and `large` put the character name in the "Title" field of the embed instead of the "Author"->"name". `medium` puts the character's image URL into the field "Thumbnail"->"url", `large` puts it in "Image"->"url".

### Capturing user input

Using a tag on choices, you can request input from a player when they press the button for that choice. The story will show a dialog where the user can enter text in a field. Once they submit their input, the text they entered is saved in a global variable in the story and then the story continues by selecting that choice.

To achieve this, you

- declare a [global variable](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#1-global-variables), giving it a name and an initial value (of type content, so a string),
- add the `input:` tag to a choice, giving it an input type (`text`) and the name of the variable to fill,
- and then use the variable as you see fit after the choice.

Example:

```
VAR name = ""

May I ask what your name is?

* [I'd rather not say.]
  Oh, well, never mind then.
* [Sure, my name is... # input: text, name]
  Nice to meet you, {name}!
```

For now, only the input type `text` is available. This will prompt the user to enter text in a single line text field which is (currently) limited to 250 characters. If the variable already had some text stored in it when the user clicks the choice button, then the text field presented to the user will have that text prefilled into it.

The text of the choice is used as a label for the input field in the dialog. Note that you can only use one input tag on a choice.

### Choice button colours

By default, buttons for choices are shown in grey. This makes them look quite neutral and provides an overall calm and sober look and reading flow. But this might not always be what you're after.

Discord supports a few more button styles, some of which are available to be used in your stories: "primary" (blue), "secondary" (grey, default), "success" (green) and "danger" (red). To see them in action you can use the [Discord Embed Builder](https://autocode.com/tools/discord/embed-builder/) tool where you can add buttons under "Components".

You can use this to express semantic differences between the choices or to make your story look more alive. But don't go too wild with it. Also consider that colourblind people might not be able to tell the difference between some of the colours, so don't rely on just the colours to tell the choices apart.

In your story file you can set a default style for all choice buttons and you can also adjust the style for individual choices.

To give a single choice a different button style, use the `button-style` tag on it, like so:

`* [Don't click this button! # button-style: danger]`

To change the default button style for all choices from "secondary" to something else, use a global tag like the following:

`# default-button-style: primary`

### Other helpful tags

By default, the bot will try to combine multiple lines of text from your story into single messages (with linebreaks) as much as possible. This helps sending the messages to the user faster, as Discord will slow the bot down if it sends too many messages at once, which is not a nice experience for the player, as they will have to wait for more lines to appear.

There are cases where you might want individual lines to stand out more as separate messages though. You can achieve this by appending the tag `standalone` at the end, like so:

`This line will be sent as an individual message. # standalone`

Some lines will be sent as separate messages anyway, like lines containing URLs (otherwise an image would be shown below a long block of text instead of where it was included), or character speech.

Apart from Discord taking its sweet time to accept more messages from the bot (which is outside of your control), you might want to introduce a dramatic pause on purpose. You can do this with the `pause` tag. The effect is that the bot will indicate to the user that it is typing and wait three seconds before sending the next line. The tag can either appear on a line on its own or after some text, in which case it will create the pause before sending that text.

Example:

```
What do you say?
Ok, I'll do it. # pause
```

This will turn into

```
What do you say?
··· Bot is typing...
(Three seconds later)
Ok, I'll do it.
```

Introducing a pause works best right after the user made a choice. If it appears in the middle of multiple lines of text, the user will be busy reading those first (since the bot sends them all out in one go). And so, when they finally get to the point where you introduced the pause, the pause effect will already have happened and they wouldn't even have noticed.

### Limitations

- Story files may not be larger than 10 MB. This is to make sure the bot's storage is not filled up by lots of stories. Remember that embedded images are not included in the story file. You're just including links to images stored elsewhere on the Web. So 10 MB for a text file is plenty of space. In future this might even be reduced if necessary.
- You can only have up to 25 choices at once. The bot simply can't show more buttons than that at once in Discord. If you go above this, the user will receive a warning that not all choices are visible to them.
- Button labels can only be 80 characters or less in Discord. If a choice text is longer than that, the bot will list all the choices numbered and in full as text above the buttons. The buttons themselves will be numbered the same way and their labels will be abbreviated with an ellipsis where necessary.

### Exporting

Once you wrote your story, it's time to hand it over to the server admin to set it up on the server and try it out. But you need to provide it in the right format (or let the server admin deal with it :D ). **ink** stories exist in two file formats: the textual format `.ink` which you can read and write in, and the compiled `.json` format. The bot only accepts stories in the compiled format for now.

If you wrote your story in Inky, you can export your story to that format using the menu "File" -> "Export to JSON…".
There's a command-line tool called [inklecate](https://github.com/inkle/ink/releases) which can do the same thing.

### Testing your story

All this is just mere theory and hard to visualise if you can't try it out. The best way to test your story is in tools like Inky (and inklewriter). All the additional syntax described here, however, will not show up as desired in Inky. You need to playtest that with the bot on Discord!

You will need the help of the server admin for this step (unless you're the admin yourself). Once you give them your compiled story file, they can upload it to the server. Before they press the "Publish story..." button to release the story and post it publicly, the story will be in a "testing" stage. In this state, only you and the server admin can see the story (provided they set you as the "owner" of the story). This allows you to run the story like a normal user, using the `/story start` command.

You can make changes to your story if necessary and send them a new file which they can use to [replace the existing file](#editing-existing-stories) of the story. Hopefully, this gives you enough opportunity to see your story in action and work out all the kinks before the story is eventually published.

### Finding out about problems

Even if you extensively playtested your story, some issues might slip through. While users are playing your story, the story engine might encounter some problems with it. In this case it will look up who is set as the "owner" of the story and send a report about the problems to that person via DMs.

Types of problems to expect are:

- warnings and errors reported by the **ink** engine,
- more than 25 choices being present at once,
- the **ink** engine taking too long to calculate the next steps - this can be an indication of an infinite loop in your code.

You will only receive one report for each category of error, even if the same type of problem appears in other places of the story - to make sure you're not spammed with DMs when lots of people play the story.

In many of those situations the playthrough will be stopped for the user as the story is considered broken. You will need to fix the problem and provide a new file that the server admin can use to [replace the existing story file](#editing-existing-stories) with. This will reset all reports and you will be able to receive DMs about problems again.

## Adding stories to your server

As a server admin, you can add stories to a server using the `/manage-stories` commands. Technically everyone with the "Manage Server" permission can do this - or anyone who has been given access to the command in the server's "Integrations" settings. It is not recommended to hand out this permission to everyone though as you are responsible for the content in your server.

### Uploading stories

To add a new story, you first need a story file in [compiled/exported `.json` format](#exporting). `/manage-stories create` lets you upload a story file to create a story. The first parameter `ink-file` is for attaching the story file.

The second, optional, parameter `owner` lets you set the owner of the story. This is usually the same person as the author. The role of the owner is twofold: they will be allowed to see and playtest the story before it is published (as will you), and they will receive reports by the bot about any problems in the story that come up during play. Set this to whoever created the story file. If you leave this parameter empty, it defaults to you.

Once uploaded, the bot will check a few things: the [upload limit of 10 MB](#limitations), if the story has the right file type, if the story file is a valid **ink** story and can at least be started, and if it contains any [metadata](#metadata). If sufficient metadata is found in the story file, the story will immediately go to the "testing" stage where it can be playtested (by you and the owner) before being published. If not enough metadata was found, you will be asked to provide it first. You can fill out some text fields in a modal dialog to describe the story. The title is the only required field. All metadata can still be changed at a later stage.

Note that the titles of the stories in your server need to be unique. Also, you can only have up to 25 stories in a server.

### Publishing stories

Once you're ready to publish the story (if the owner has playtested it enough), you can do this by pressing the "Publish story..." button. This will lead to a message which gives you a few options how and where to publish the story. By default, publishing a story makes it appear in lists for every server member when using the `/story` command. It will also make a public post in the current channel, which lets users see that the story exists and provides a button for them to easily start playing it.

Options for publishing are:

- Via a drop-down you can select if you want the story to be listed or unlisted. Unlisted stories will not be available in this list of stories when using the `/story start` or `/story show` commands. So they cannot be started that way.
- Via another drop-down you can choose a channel where the bot should post about the story, if you don't want the post to appear in the current channel. (Alternatively, you can go to another channel, use the `/manage-stories show` command there, select your story and go into the publishing process there.) Maybe you want to have the post in a hidden channel that players will only get access to later, if they get assigned a certain role by you?
- The button "Publish and post" will make the story playable by others and will make the bot post a message about it. The default message has a random text by the bot, a box showing the story with its author, title and teaser text information and a "Start playing" button.
- The button "Publish with custom message post" opens a modal dialog with a text field. Here you can optionally enter a custom message or leave the text field empty and press "Submit". This will make the bot post a message using just the custom message text you entered (if any) and the "Start playing" button. There will be no random text by the bot and no box with other story information.
- The button "Publish and don't post" will make the story playable by others, but the bot will not make any post about it. (And so, the channel selection drop-down is ignored for this.) If the story is set to "Listed", people will still be able to find it using `/story start` or `/story show`. If not, then there is no way for anyone to start the story for now. You can still make the bot post about it later on. Or you can use [story suggestions](#suggesting-other-stories) to lead people from one story into another.

### Viewing and managing existing stories

`/manage-stories show` will list all stories that exist on the server and that at least have a title (so they are either in the "testing" stage or already published). You can use the `title` parameter of the command to see details about a specific story or you can use the select menu below the list to get the same thing.

The detailed view has some administrative buttons:

- You can change its metadata.
- You can change if it is listed or not.
- You can set up [suggested stories](#suggesting-other-stories).
- If the story is in testing, you can start a playtest or publish it.
- If it is published, you can post it.
- And finally, you can delete the story.

Stories in testing will be deleted immediately by pressing the button. Stories that have already been published are a bit more protected. The story will initially be hidden once you press the button, and all plays by users will be stopped. You will be provided with an undo button which will bring the story back. If you don't undo the delete, the story will be properly deleted after about a day. Note that the story's title is still reserved during that time, so you can't upload another story with the same title until it is fully deleted. You also can't create additional stories if you're at the limit of 25, until the story is fully deleted.

### Suggesting other stories.

You can create a connection between two stories such that when a player finishes one, they get presented with a message and button to start the other. This is called a suggestion.
(This is, by the way, the only way for players to start playing stories that have been published unlisted and without a post.)

Pressing the button "Setup suggested stories" in the detailed view of a story brings up a message that lets you set up such suggestions. Initially you see a drop-down where you can select another story that you want to suggest to the player after they finished the current one. Once you selected one, a modal dialog opens that lets you enter an optional message to go along with your suggestion. If you leave this empty, the bot will automatically pick a random predefined message when suggesting the story. After confirming the dialog, your suggestion is saved and you see a preview of how it will look to the player. You have some buttons for editing the suggestion (which brings up the modal dialog again), deleting the suggestion (which happens immediately without confirmation) or simply going back to the initial message. The initial message is now updated to show which stories are currently set up as suggested. There you can either select another story to be suggested (with the first drop-down) or select one of the existing suggestions in the second drop-down in other to edit it.

### Editing existing stories

Finally, `/manage-stories edit` lets you edit a story: you can replace its story file (if the owner provided you with a fixed one after playtesting for example) and you can change the owner. Replacing the story file will stop all running plays (as they might otherwise end up in an invalid state). Replacing the story file or changing the owner will also reset reports for the story, so already [reported problems](#finding-out-about-problems) will be reported again.
