I still have plans and ideas for how to extend the bot in the future. Any input on this is very welcome!

## Role-play features

- Location and scene art: I want to find ways to include art created for role-play worlds in the bot's functionality. One way would be to let people upload drawings of locations represented by the configured role-play channels. Commands like `/bookmark` and `/goto` might then randomly pick an image from the ones uploaded for that location and show it with the message. Maybe people could also upload drawings of events in the lore of the world - and a new command could randomly pick one of those images and show it for people to enjoy. This idea isn't fully fleshed out yet, so suggestions are welcome.
- Bring more randomness, uncertainty, unexpectedness into role-play.
  - Admin defined NPCs with random answers.
  - Pre-written adventures that the players can go through, maybe by voting on the next step.
  - Admin defined events, random events, stories.
  - Challenging other players to determine a winner, e.g. via rock paper scissors or a coin toss.
- Saving information about characters (location, items, alignment, other attributes) and maybe about factions. Not entirely sure what this would be used for and it might be slightly out of scope since the bot is more about narrative / storytelling role-play rather than simulation-based role-play systems. Maybe a more narrative approach would be to save character bios and other lore information in the bot and provide it on command.
- Explore other opportunities to support [worldbuilding](https://en.wikipedia.org/wiki/Worldbuilding).

## Other changes to the bot

- Editing bot messages: Discord is working on letting bots open modal dialogs with text fields. I might be able to use this to let users edit certain messages sent by the bot (e.g. `/narrate` or `/bookmark` replies), instead of having to delete and re-send the message. This is especially useful if more messages have already been posted after the one you want to change, so deleting and re-creating it is not an option.
- Uploading alt avatars: Discord is working on letting users upload attachments when using commands. I can use that for `/config-alt` to let users upload their avatar images instead of having to provide a URL.
- Internationalisation: The bot's commands and message texts will be translated to a few other languages. I'm just waiting for Discord to add support for this (which should arrive soon).
- Command permissions: Discord will soon release a new permission system for commands. This will make it easier to restrict commands like `/config` to users with certain permissions (without requiring the server owner to have a role with the admin permission). It will also let server owners change who can use commands. For example they could allow users with a certain role to use `/config-alt` for creating alternate characters.
- Simplify configuration with modal dialogs containing forms, once Discord added support for those.
- Make sure the bot is ready to be used on other servers / many servers, depending on how popular it gets.
