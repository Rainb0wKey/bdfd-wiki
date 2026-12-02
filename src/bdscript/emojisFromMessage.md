# $emojisFromMessage
Extracts all custom and standard emojis from the given text in the order they appear.

## Syntax
```
$emojisFromMessage[Text;(Separator)]
```

### Parameters
- `Text` `(Type: String || Flag: Required)`: The text to search for emojis.
- `Separator` `(Type: String || Flag: Optional)`: The separator used to join multiple found emojis (defaults to `, `).

## Example
```
$nomention
Found emojis: $emojisFromMessage[$message]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example Hello 👋 world 🌍! Custom emoji -> <e:https://avatars.githubusercontent.com/u/63750675>
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Found emojis: 👋, 🌍, <e:https://avatars.githubusercontent.com/u/63750675>
```

```admonish question title="What is this?"
How [`$message`](./message.md) works?
```
