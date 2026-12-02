# $banCount[]
Returns the total number of banned users in the given server.

```admonish info
This count is updated at most once every 30 seconds.
```

```admonish info
The maximum number of banned users that can be returned is 10,000.
```

## Syntax
```
$banCount[Guild ID]
```

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "Ban Members"
```

### Parameters
- `Guild ID` `(Type: Snowflake || Flag: Required)`: The ID of the server you want to get the ban count from.

## Example
```
$nomention
Banned users: $banCount[$message]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example 566363823137882154
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Banned users: 67
```

```admonish question title="What is this?"
How [`$message`](./message.md) works?
```