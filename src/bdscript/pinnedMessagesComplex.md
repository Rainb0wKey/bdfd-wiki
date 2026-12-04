# $pinnedMessages[]
Returns the IDs of up to 250 pinned messages in the specified channel, ordered from most recently pinned to oldest.

## Syntax
```
$pinnedMessages[Channel ID;(Separator;Limit)]
```

### Parameters
- `Channel ID` `(Type: Snowflake || Flag: Required)`: The ID of the channel to retrieve pinned messages from.
- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple returned message IDs (defaults to `, `).
- `Limit` `(Type: Integer || Flag: Optional)`: The maximum number of pinned message IDs to return (defaults to `50`).

```admonish info
The `Limit` must be between `1` and `250`.
```

## Example
```
$nomention
Last 5 pinned message IDs: $pinnedMessages[$channelID;, ;5]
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
    Last 5 pinned message IDs: 847156921224265798, 567755771983429652
```

```admonish question title="What is this?"
How [`$channelID`](./channelID.md) works?
```
