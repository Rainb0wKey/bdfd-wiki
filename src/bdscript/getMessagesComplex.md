# $getMessages[]
Returns the IDs of up to 100 messages in the specified channel, ordered from newest to oldest.

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "Read Message History"
```

## Syntax
```
$getMessages[Channel ID;(Limit;Before;After;Separator)]
```

### Parameters
- `Channel ID` `(Type: Snowflake || Flag: Required)`: The ID of the channel to retrieve messages from.
- `Limit` `(Type: Integer || Flag: Optional)`: The maximum number of message IDs to return (defaults to `50`).

```admonish info
The `Limit` must be between `1` and `100`.
```
- `Before` `(Type: Snowflake || Flag: Optional)`: A message ID to get messages sent before it.
- `After` `(Type: Snowflake || Flag: Optional)`: A message ID to get messages sent after it.

```admonish warning
You can use either `Before` or `After`, but **not both** at the same time.
```

- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple returned message IDs (defaults to `, `).

## Example
```
$nomention
Last 5 message IDs: $getMessages[$channelID;5]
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
    Last 5 message IDs: 1578163565435818217, 1578162802475008212, 1578162800126205954, 1578162025388048556, 1578162023903006773
```

```admonish question title="What is this?"
How [`$channelID`](./channelID.md) works?
```