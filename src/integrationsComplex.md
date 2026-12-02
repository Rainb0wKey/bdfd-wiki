# $integrations[]
Returns a specific property for every integration in the current server (such as bots, Twitch, YouTube, etc.).

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "Manage Server"
```

## Syntax
```
$integrations[(Separator;Property)]
```

### Parameters
- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple values (defaults to `, `).
- `Property` `(Type: Enum || Flag: Optional)`: The specific integration property to retrieve (defaults to `id`).

```admonish info title="Available Properties"
- `id` — The unique ID of the integration.
- `name` — The name of the integration.
- `type` — The platform or type of the integration (e.g., `twitch`, `youtube`, `discord`).
- `enabled` — Checks if the integration is enabled (`true` or `false`).
- `accountID` — The external account ID linked to the integration.
- `applicationID` — The bot or application ID associated with the integration.
```

## Example
```
$nomention
Integration names: $integrations[, ;name]
Integration types: $integrations[, ;type]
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
    Integration names: BDFD Support, MasterBot
    Integration types: discord, discord
```
