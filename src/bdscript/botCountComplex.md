# $botCount[]
Returns the total number of bots in the given server.

```admonish warning
This function only works on servers with fewer than 10,000 members.
```

## Syntax
```
$botCount[Guild ID]
```

### Parameters
- `Guild ID` `(Type: Snowflake || Flag: Required)`: The ID of the server you want to get the bot count from.

## Example
```
$nomention
Bots on this server: $botCount[$message]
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
    Bots on this server: 15
```

```admonish question title="What is this?"
How [`$message`](./message.md) works?
```

~~~admonish tip title="Solution for big servers"

```
$nomention
Bots on this server: $try $botCount[$message] $catch 🤷‍♂️ Unknown $endtry
```

How [`$try`](./try.md), [`$message`](./message.md), [`$catch`](./catch.md) and [`$endtry`](./endtry.md) works?

~~~
