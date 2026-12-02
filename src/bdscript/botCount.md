# $botCount
Returns the total number of bots in the current server.

```admonish warning
This function only works on servers with fewer than 10,000 members.
```

## Syntax
```
$botCount
```

## Example
```
$nomention
Bots on this server: $botCount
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
    Bots on this server: 12
```

~~~admonish tip title="Solution for big servers"

```
$nomention
Bots on this server: $try $botCount $catch 🤷‍♂️ Unknown $endtry
```

How [`$try`](./try.md), [`$catch`](/catch.md) and [`$endtry`](./endtry.md) works?

~~~


