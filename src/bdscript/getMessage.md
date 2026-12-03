# $getMessage
Gets data from the provided message.

## Syntax
```
$getMessage[Channel ID;Message ID;(Property)]
```

### Parameters
- `Channel ID` `(Type: Snowflake || Flag: Required)`: The channel that this message belongs to.
- `Message ID` `(Type: Snowflake || Flag: Required)`: The message to get the data from.
- `Property` `(Type: Enum || Flag: Optional)`: The message data to get. The default is `content`.

```admonish info title="Available Properties"
- `content` — The text content of the message.
- `authorID` — The ID of the message author.
- `username` — The username of the message author.
- `avatar` — The avatar URL of the message author.
- `timestamp` — The Unix timestamp (in seconds) when the message was sent.
- `editedTimestamp` — The Unix timestamp (in seconds) when the message was last edited (empty if never edited).
- `type` — The type of the message
- `flags` — The message flags bitfield.
- `pinned` — Checks if the message is pinned (`true` or `false`).
- `referenceID` — The ID of the referenced message (if the message is a reply or forward).
- `threadID` — The ID of the thread started from this message (if any).
- `webhookID` — The ID of the webhook that sent the message (if sent by a webhook).
- `attachmentCount` — The number of attachments in the message.
- `embedCount` — The number of embeds in the message.
- `stickerIDs` — A list of sticker IDs attached to the message (separated by `, `).
- `isForwarded` — Checks if the message is a forwarded message (`true` or `false`).
```

## Example
```
$nomention
$argsCheck[>2;Please provide a channel and message ID! Usage: `!quote (channel) (messageID)`]
$description[$getMessage[$findChannel[$message[1]];$message[2]]]
$color[#673ab7]
$authorIcon[$getMessage[$findChannel[$message[1]];$message[2];avatar]]
$author[$getMessage[$findChannel[$message[1]];$message[2];username]#$discriminator[$getMessage[$findChannel[$message[1]];$message[2];authorID]]]
```

![example](https://user-images.githubusercontent.com/69215413/122654424-3e078580-d119-11eb-9524-e68f08f787d7.png)
