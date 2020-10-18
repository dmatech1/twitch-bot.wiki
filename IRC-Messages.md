# Introduction

# Commands

The [official documentation](https://dev.twitch.tv/docs/irc/commands) seems to be mostly complete.

| Command                               | Description                                                                 | Docs |
|---------------------------------------|-----------------------------------------------------------------------------|------|
| [`CLEARCHAT`](#clearchat)             | Clears all messages in a channel or all messages from a given user.         | [Command](https://dev.twitch.tv/docs/irc/commands#clearchat-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#clearchat-twitch-tags) |
| [`CLEARMSG`](#clearmsg)               | Deletes a single message from chat.                                         | [Command](https://dev.twitch.tv/docs/irc/commands#clearmsg-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#clearmsg-twitch-tags) |
| [`HOSTTARGET`](#hosttarget)           | Start/stop hosting another channel.                                         | [Command](https://dev.twitch.tv/docs/irc/commands#hosttarget-twitch-commands) |
| [`NOTICE`](#notice)                   | Notices from the server.                                                    | [Command](https://dev.twitch.tv/docs/irc/commands#notice-twitch-commands) |
| [`RECONNECT`](#reconnect)             | Server requesting that the client reconnect.                                | [Command](https://dev.twitch.tv/docs/irc/commands#reconnect-twitch-commands) |
| [`GLOBALUSERSTATE`](#globaluserstate) | Gives information on the currently logged-in user.                          | [Tags](https://dev.twitch.tv/docs/irc/tags#globaluserstate-twitch-tags) |
| [`JOIN`](#join)                       | Joins a channel.                                                            |      |
| [`PART`](#part)                       | Leaves a channel.                                                           |      |
| [`PING`](#ping)                       | Requests a `PONG` from the other side of the connection.                    |      |
| [`PONG`](#pong)                       | Response to a `PING` from the other side of the connection.                 |      |
| [`PRIVMSG`](#privmsg)                 | Sends a message to a channel.                                               | [Tags](https://dev.twitch.tv/docs/irc/tags#privmsg-twitch-tags) |
| [`ROOMSTATE`](#roomstate)             | Communicates channel settings like slow mode.                               | [Command](https://dev.twitch.tv/docs/irc/commands#roomstate-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#roomstate-twitch-tags) |
| [`USERNOTICE`](#usernotice)           | User events in a channel (including raids and subscriptions).               | [Command](https://dev.twitch.tv/docs/irc/commands#usernotice-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#usernotice-twitch-tags) |
| [`USERSTATE`](#userstate)             | User state data in a channel (including color, badges, and allowed emotes). | [Command](https://dev.twitch.tv/docs/irc/commands#userstate-twitch-commands), [Tags](https://dev.twitch.tv/docs/irc/tags#userstate-twitch-tags) |

## `CLEARCHAT`

## `CLEARMSG`

## `HOSTTARGET`

## `NOTICE`

## `RECONNECT`

## `GLOBALUSERSTATE`

## `JOIN`

Joins a channel (see [RFC-2812](https://tools.ietf.org/html/rfc2812#section-3.2.1) for details).

Sample request:
```
<< JOIN #dmatech
```

Sample response:
```
>> :dmatech!dmatech@dmatech.tmi.twitch.tv JOIN #dmatech
```

## `PART`

## `PING`

Requests a `PONG` response from the other side of the connection.  See [RFC-2812](https://tools.ietf.org/html/rfc2812#section-3.7.2) for more information.

## `PONG`

## `PRIVMSG`

## `ROOMSTATE`

## `USERNOTICE`

This message can be used for a variety of events.  Each event has a set of applicable tags.

| `msg-id`                     | Message     |
|------------------------------|-------------|
| `anongiftpaidupgrade`        | `display-name` is continuing the Gift Sub they got from an anonymous user! |
| `bitsbadgetier`              |             |
| `communitypayforward`        | `display-name` is paying forward the Gift they got from `msg-param-prior-gifter-display-name` to the community! |
| `giftpaidupgrade`            | `display-name` is continuing the Gift Sub they got from `msg-param-sender-name`! |
| `highlighted-message`        |             |
| `primecommunitygiftreceived` |             |
| `primepaidupgrade`           | `display-name` converted from a Prime sub to a Tier 1 sub! |
| `raid`                       | `msg-param-viewerCount` raiders from `msg-param-displayName` have joined! |
| `resub`                      | `display-name` subscribed with `msg-param-sub-plan`. They've subscribed for `msg-param-cumulative-months` months!<br/><br/>`display-name` subscribed with `msg-param-sub-plan`. They've subscribed for `msg-param-cumulative-months` months, currently on a `msg-param-streak-months` month streak! |
| `rewardgift`                 |             |
| `ritual`                     |             |
| `skip-subs-mode-message`     |             |
| `standardpayforward`         |             |
| `sub`                        |             |
| `subgift`                    | `display-name` gifted a Tier 1 sub to `msg-param-recipient-user-name`! They have given `msg-param-sender-count` Gift Subs in the channel!<br/><br/>`display-name` gifted `msg-param-gift-months` months of Tier 1 to `msg-param-recipient-display-name`. They've gifted `msg-param-sender-count` months in the channel! |
| `submysterygift`             | `display-name` is gifting `msg-param-mass-gift-count` Tier 1 Subs to dmatech's community! They've gifted a total of `msg-param-sender-count` in the channel! |
| `unraid`                     | The raid has been canceled. |

## `USERSTATE`

# Tags

| Tag Name                              | Description |
|---------------------------------------|-------------|
| `badge-info`                          |             |
| `badges`                              |             |
| `ban-duration`                        |             |
| `bits`                                |             |
| `client-nonce`                        |             |
| `color`                               |             |
| `custom-reward-id`                    |             |
| `display-name`                        |             |
| `emote-only`                          |             |
| `emote-sets`                          |             |
| `emotes`                              |             |
| `flags`                               |             |
| `followers-only`                      |             |
| `id`                                  |             |
| `login`                               |             |
| `mod`                                 |             |
| `msg-id`                              |             |
| `msg-param-anon-gift`                 |             |
| `msg-param-cumulative-months`         |             |
| `msg-param-displayName`               |             |
| `msg-param-fun-string`                |             |
| `msg-param-gift-month-being-redeemed` |             |
| `msg-param-gift-months`               |             |
| `msg-param-gifter-id`                 |             |
| `msg-param-gifter-login`              |             |
| `msg-param-gifter-name`               |             |
| `msg-param-login`                     |             |
| `msg-param-mass-gift-count`           |             |
| `msg-param-months`                    |             |
| `msg-param-multimonth-duration`       |             |
| `msg-param-multimonth-tenure`         |             |
| `msg-param-origin-id`                 |             |
| `msg-param-prior-gifter-anonymous`    |             |
| `msg-param-prior-gifter-display-name` |             |
| `msg-param-prior-gifter-id`           |             |
| `msg-param-prior-gifter-user-name`    |             |
| `msg-param-profileImageURL`           |             |
| `msg-param-recipient-display-name`    |             |
| `msg-param-recipient-id`              |             |
| `msg-param-recipient-user-name`       |             |
| `msg-param-ritual-name`               |             |
| `msg-param-sender-count`              |             |
| `msg-param-sender-login`              |             |
| `msg-param-sender-name`               |             |
| `msg-param-should-share-streak`       |             |
| `msg-param-streak-months`             |             |
| `msg-param-sub-plan`                  |             |
| `msg-param-sub-plan-name`             |             |
| `msg-param-threshold`                 |             |
| `msg-param-viewerCount`               |             |
| `msg-param-was-gifted`                |             |
| `r9k`                                 |             |
| `reply-parent-display-name`           |             |
| `reply-parent-msg-body`               |             |
| `reply-parent-msg-id`                 |             |
| `reply-parent-user-id`                |             |
| `reply-parent-user-login`             |             |
| `rituals`                             |             |
| `room-id`                             |             |
| `slow`                                |             |
| `subs-only`                           |             |
| `subscriber`                          |             |
| `system-msg`                          |             |
| `target-msg-id`                       |             |
| `target-user-id`                      |             |
| `tmi-sent-ts`                         |             |
| `turbo`                               |             |
| `user-id`                             |             |
| `user-type`                           |             |
