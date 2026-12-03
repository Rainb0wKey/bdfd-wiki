# $emojiData
Returns information about a custom discord emoji on the current server.

## Syntax
```
$emojiData[Emoji;Property;(Separator)]
```

### Parameters
- `Emoji` `(Type: String || Flag: Required)`: The ID or name of the custom emoji to get information from.
- `Property` `(Type: Enum || Flag: Required)`: The specific emoji property to retrieve.

```admonish info title="Available Properties"
- `id` — The unique ID of the emoji.
- `name` — The name of the emoji.
- `animated` — Checks if the emoji is animated (`true` or `false`).
- `managed` — Checks if the emoji is managed by an external integration, such as Twitch (`true` or `false`).
- `available` — Checks if the emoji is currently available for use (`true` or `false`).
- `requireColons` — Checks if the emoji must be wrapped in colons to be used (`true` or `false`).
- `roles` — A list of role IDs restricted to using this emoji.
- `creatorID` — The ID of the user who uploaded the emoji.
- `url` — The direct image URL of the emoji.
- `mention` — The formatted mention string of the emoji (e.g., `<:name:id>`).
```

```admonish warning title="Permissions"
Required permissions that the bot must have when using `creatorID` property: "Manage Expressions"
```

- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide role IDs when using the `roles` property (defaults to `, `).

## Example
```
$nomention
Emoji name: $emojiData[$message;name]
Animated?: $emojiData[$message;animated]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example <e:https://avatars.githubusercontent.com/u/63750675>
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Emoji name: bdfd
    Animated?: false
```

```admonish question title="What is this?"
How [`$message`](./message.md) works?
```
