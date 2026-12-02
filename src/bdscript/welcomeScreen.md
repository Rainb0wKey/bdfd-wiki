# $welcomeScreen
Returns a specific property of the server's welcome screen (only works on Community servers).

```admonish warning title="Permissions"
Required permissions that the bot must have to read a disabled welcome screen: "Manage Server"
```

## Syntax
```
$welcomeScreen[Property;(Separator)]
```

### Parameters
- `Property` `(Type: Enum || Flag: Required)`: The specific welcome screen property to retrieve.

```admonish info title="Available Properties"
- `description` — The welcome message shown at the top of the screen.
- `enabled` — Checks if the welcome screen is turned on (`true` or `false`).
- `channelIDs` — The IDs of the recommended channels shown on the screen.
- `channelDescriptions` — The short descriptions written for each recommended channel.
- `channelEmojis` — The emojis next to each recommended channel.
```

- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple values when the selected property returns a list (defaults to `, `).

## Example
```
$nomention
Welcome screen enabled?: $welcomeScreen[enabled]
Description: $welcomeScreen[description]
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
    Welcome screen enabled?: true
    Description: Welcome to our server! Pick a channel below to get started.
```
