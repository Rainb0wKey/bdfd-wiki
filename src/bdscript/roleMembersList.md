# $roleMembersList
Returns a list of server members who have the specified role.

## Syntax
```
$roleMembersList[Role ID;(Separator;Format)]
```

### Parameters
- `Role ID` `(Type: Snowflake || Flag: Required)`: The ID of the role to get the members list from.
- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple returned members (defaults to `, `).
- `Format` `(Type: Enum || Flag: Optional)`: The format in which each member is returned (defaults to `username`).

```admonish info title="Available Return Formats"
- `id` — Returns the member's user ID.
- `mention` — Returns the member's mention.
- `username` — Returns the member's username.
```

## Example
```
$nomention
Members with this role: $roleMembersList[$roleID[$message];, ;username]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example Staff
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Members with this role: rainbow_key, kubastick
```

```admonish question title="What is this?"
How [`$roleID[]`](./roleID.md) and [`$message`](./message.md) work?
```
