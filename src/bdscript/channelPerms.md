# $channelPerms
Returns the permissions a role or member has in a specific channel, taking channel permission overwrites into account.

## Syntax
```
$channelPerms[Channel ID;(ID;Separator)]
```

### Parameters
- `Channel ID` `(Type: Snowflake || Flag: Required)`: The ID of the channel to check permissions in.
- `ID` `(Type: Snowflake || Flag: Optional)`: The ID of the role or user to check permissions for. If left empty, defaults to `@everyone`.
- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple returned permissions (defaults to `, `).

## Example
```
$nomention
Your channel permissions: $channelPerms[$channelID;$authorID]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Your channel permissions: CREATE_INSTANT_INVITE, ADD_REACTIONS, VIEW_AUDIT_LOG, PRIORITY_SPEAKER, STREAM, VIEW_CHANNEL, SEND_MESSAGES, SEND_TTS_MESSAGES, EMBED_LINKS, ATTACH_FILES, READ_MESSAGE_HISTORY, USE_EXTERNAL_EMOJIS, CONNECT, SPEAK, CHANGE_NICKNAME, USE_APPLICATION_COMMANDS, REQUEST_TO_SPEAK, USE_EXTERNAL_STICKERS, SEND_MESSAGES_IN_THREADS, USE_EMBEDDED_ACTIVITIES, USE_EXTERNAL_SOUNDS, SEND_POLLS
```

```admonish question title="What is this?"
How [`$channelID`](./channelID.md) and [`$authorID`](./authorID.md) work?
```
