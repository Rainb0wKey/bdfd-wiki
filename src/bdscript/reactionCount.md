# $reactionCount
Returns how many users reacted to a specific message with the given emoji.

## Syntax
```
$reactionCount[Channel ID;Message ID;Emoji;(Type)]
```

### Parameters
- `Channel ID` `(Type: Snowflake || Flag: Required)`: The ID of the channel where the message is located.
- `Message ID` `(Type: Snowflake || Flag: Required)`: The ID of the message to check reactions on.
- `Emoji` `(Type: Emoji || Flag: Required)`: The emoji to count reactions for.

```admonish info
- For custom Discord emojis, use the emoji mention: `<:EMOJI_NAME:EMOJI_ID>`
- For Unicode emojis, you can just use the emoji itself (for example: 👋).
```

- `Type` `(Type: Enum || Flag: Optional)`: The type of reactions to count (defaults to `all`).

```admonish info title="Available Types"
- `all` — Counts both standard and super reactions combined.
- `normal` — Counts only standard reactions.
- `burst` — Counts only super reactions.
```

## Example
```
$nomention
Reaction count: $reactionCount[$channelID;$message;❤️]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    Message ID: 1577787543427088542
  reactions:
    - emoji: https://upload.wikimedia.org/wikipedia/commons/7/70/Symbolic_Love_Heart.png
      count: 14
      reacted: true
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example 1577787543427088542
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Reaction count: 14
```

```admonish question title="What is this?"
How [`$channelID`](./channelID.md) and [`$message`](./message.md) work?
```
