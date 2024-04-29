## BingusBoingus Discord Bot 🤖

## Overview

BingusBoingus is a Discord bot designed to add fun and utility to your Discord server. The bot is capable of handling slash commands and autoresponses to enhance the user experience.

## Version 1.6.0 Features 🎉

- Users are now able to save their birthday to get a server-wide shoutout out from bingus on their special day. This shoutout can easily be deactivated or activated again for any User themselves. To save your date of birth use:

/addbirthday 🎂
- Usage: `/addbirthday (day: <number-input>, month: <number-input>, year: <number-input>)`

Description: Will save the users date of birth.

- to enable or disable the shoutout use one of the two commands respectively:

`/deactivate-birthday-shoutout` or `/activate-birthday-shoutout`

## Version 1.2.0 Features 🎉

- Bingus is now able to create a poll. Bingus will save upvotes/downvotes count and userIds of voting users and the creator of the poll. No user data other than the id is stored. We do not know 
  which user the id belongs to. We do not share which users voted or what they voted for!

/poll ☝️👇
- Usage: `/poll (topic: <input>)`

Description: Will create a poll about the topic which users can interact with. The poll can only be closed by its creator.

## Version 1.1.1 Features 🎉

- Bingus is now able to save quotes thanks to a mongo database 🗡️

The following slash are additionaly available since version 1.1.1:

/quote 📚
- Usage: `/quote (phrase: <input>)`

Description: Will save a quote from you with a username and Timestamp.

/randomquote 🎲
- Usage: `/randomquote`

Description: Will get a random quote from the database and post it into the channel.


## Version 1.0.0 Features 🎉
- Autoresponses
- Slash Commands 🗡️

The following slash commands are available:

/bug 🐛
- Usage: `/bug`

Description: Provides a link to report a bug.

/cbd 📜
- Usage: `/cbd`

Description: Retrieves a verse from lucio101.

/coinflip 💰
- Usage: `/coinflip`

Description: Allows the bot to throw a coin for you.

/gold 🏆
- Usage: `/gold`

Description: Fetches a verse from a friend.

/hello 👋
- Usage: `/hello`

Description: Displays a "hello world" message. (Currently not in use)

/ping 🏓
- Usage: `/ping`

Description: Provides a funny response. (Currently not in use)

/reported 📢
- Usage: `/reported`

Description: Shares a funny GIF of swag.

## Autoresponses 📝
BingusBoingus also automatically responds to certain messages using regex. The autoresponses trigger when the bot detects the following:

- Messages with 150 characters or more 📄
- Messages containing links starting with "https://" 🔗
- Messages mentioning any of the following keywords: "wag1", "wadim", "digga", "alina", "monke", "hego", "bingus", "spoingus" 🗣️

## Scheduled Tasks
Since v1.7.0 BingusBoingus will send a special message on the first day of each month.
