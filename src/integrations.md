# $integrations
Returns a list of integration IDs for the current server (such as bots, Twitch, YouTube, etc.).

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "Manage Server"
```

## Syntax
```
$integrations
```

```admonish info
The returned IDs are separated by `, `.
```

## Example
```
$nomention
Server integrations: $integrations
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
    Server integrations: 1087845797523116032, 566613317972394004
```
