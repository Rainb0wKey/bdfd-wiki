# $getCreationDateTimestamp
Returns the creation date of a Discord Snowflake ID (such as a user account, server, channel, role, message, etc.) as a Unix timestamp.

## Syntax
```
$getCreationDateTimestamp[Discord ID;(Time unit)]
```

### Parameters
- `Discord ID` `(Type: Snowflake || Flag: Required)`: The Discord ID you want to get the creation timestamp for (User/Server/Channel/Role/Message).
- `Time unit` `(Type: Enum || Flag: Optional)`: The unit of time for the returned timestamp (defaults to `s`).

```admonish info title="Available Time Units"
- `s` — Seconds
- `ms` — Milliseconds
```

## Example
```
$nomention
Account created: $getCreationDateTimestamp[$authorID]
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
    Account created: 1611656331
```

```admonish question title="What is this?"
How [`$authorID`](./authorID.md) works?
```