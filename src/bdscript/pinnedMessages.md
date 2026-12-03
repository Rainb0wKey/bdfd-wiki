# $pinnedMessages
Returns the IDs of all pinned messages in the current channel (up to 250), ordered from most recently pinned to oldest.

```admonish info
The returned message IDs are separated by `, `.
```

## Syntax
```
$pinnedMessages
```

## Example
```
$nomention
Pinned message IDs: $pinnedMessages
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
    Pinned message IDs: 847156921224265798, 567755771983429652
```
