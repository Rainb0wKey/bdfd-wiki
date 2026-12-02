# $banCount
Returns the total number of banned users in the current server.

```admonish info
This count is updated at most once every 30 seconds.
```

```admonish info
The maximum number of banned users that can be returned is 10,000.
```

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "Ban Members"
```

## Syntax
```
$banCount
```

## Example
```
$nomention
Banned users: $banCount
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
    Banned users: 42
```
