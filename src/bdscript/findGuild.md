# $findGuild
Finds a server's ID using its ID, name, or invite link.

```admonish warning
The bot must be in the server for this function to find it.
```

## Syntax
```
$findGuild[Guild;(Return current guild id?)]
```

### Parameters
- `Guild` `(Type: String || Flag: Required)`: The server's ID, name, or invite link to find.
- `Return current guild id?` `(Type: Bool || Flag: Optional)`: Whether to return the current server's ID if no server was found. The default is `no`.

## Example
```
$nomention
Server ID: $findGuild[$message]
```

``` discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example Bot Designer for Discord Official Server
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Server ID: 566363823137882154
```

```admonish question title="What is this?"
How [`$message`](./message.md) works?
```
