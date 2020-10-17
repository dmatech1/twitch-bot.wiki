# Introduction

## Commands

The [official documentation](https://dev.twitch.tv/docs/irc/commands) seems to be mostly complete.

| Command           | Description                                                                 | Docs | Notes |
|-------------------|-----------------------------------------------------------------------------|------|-------|
| `CLEARCHAT`       | Clears all messages in a channel or all messages from a given user.         | [Command](https://dev.twitch.tv/docs/irc/commands#clearchat-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#clearchat-twitch-tags) |       |
| `CLEARMSG`        | Deletes a single message from chat.                                         | [Command](https://dev.twitch.tv/docs/irc/commands#clearmsg-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#clearmsg-twitch-tags) |       |
| `HOSTTARGET`      | Start/stop hosting another channel.                                         | [Command](https://dev.twitch.tv/docs/irc/commands#hosttarget-twitch-commands) |       |
| `NOTICE`          | Notices from the server.                                                    | [Command](https://dev.twitch.tv/docs/irc/commands#notice-twitch-commands) |       |
| `RECONNECT`       | Server requesting that the client reconnect.                                | [Command](https://dev.twitch.tv/docs/irc/commands#reconnect-twitch-commands) |       |
| `GLOBALUSERSTATE` | Gives information on the currently logged-in user.                          | [Tags](https://dev.twitch.tv/docs/irc/tags#globaluserstate-twitch-tags) |       |
| `JOIN`            | Joins a channel.                                                            |      |       |
| `PART`            | Leaves a channel.                                                           |      |       |
| `PING`            | Requests a `PONG` from the other side of the connection.                    |      |       |
| `PONG`            | Response to a `PING` from the other side of the connection.                 |      |       |
| `PRIVMSG`         | Sends a message to a channel.                                               | [Tags](https://dev.twitch.tv/docs/irc/tags#privmsg-twitch-tags) |       |
| `ROOMSTATE`       | Communicates channel settings like slow mode.                               | [Command](https://dev.twitch.tv/docs/irc/commands#roomstate-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#roomstate-twitch-tags) |       |
| `USERNOTICE`      | User events in a channel (including raids and subscriptions).               | [Command](https://dev.twitch.tv/docs/irc/commands#usernotice-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#usernotice-twitch-tags) |       |
| `USERSTATE`       | User state data in a channel (including color, badges, and allowed emotes). | [Command](https://dev.twitch.tv/docs/irc/commands#userstate-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#userstate-twitch-tags) |       |
